# DSPy4J: Java Porting Plan

## Executive Summary

DSPy is a framework for programming language models declaratively, providing:
- **Signatures**: Type-safe input/output specifications for LM tasks
- **Modules**: Composable building blocks (Predict, ChainOfThought, ReAct, etc.)
- **Optimizers (Teleprompters)**: Algorithms to automatically improve prompts and demonstrations
- **Adapters**: Format converters between DSPy and various LM APIs

**Scope**: ~135 Python files, ~24,000 lines of code in the core `dspy` package

**Target**: JDK 21+, Pure Java, Maven build

---

## Decisions Made

| Decision Point | Choice | Rationale |
|----------------|--------|-----------|
| **LM Provider** | OpenAI/Azure OpenAI first, LangChain4j for abstraction | Primary use case; LangChain4j provides mature multi-provider support |
| **Signature Approach** | Hybrid (Annotations + Builder) | Type safety where possible, flexibility where needed |
| **Build System** | Maven | Standard, widely understood, "normal Java" approach |
| **Async Model** | CompletableFuture | Standard Java async, well-understood by all Java developers |
| **Testing** | JUnit 5 | De facto standard for modern Java testing |
| **Code Execution** | Sandboxed via GraalJS (optional sub-module) | Security-conscious, opt-in feature |
| **Optimizer Priority** | BootstrapFewShot → GEPA → MIPROv2 | Core first, then hot features, then complex ones |

---

## 1. Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                          User Application                            │
├─────────────────────────────────────────────────────────────────────┤
│                     DSPy Module System                               │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │  Module (with metaclass-based initialization)                │    │
│  │  ├── Predict (base prediction module)                       │    │
│  │  ├── ChainOfThought, ReAct, CodeAct, ProgramOfThought       │    │
│  │  └── Custom user modules                                     │    │
│  └─────────────────────────────────────────────────────────────┘    │
├─────────────────────────────────────────────────────────────────────┤
│  ┌─────────────────┐  ┌─────────────────┐  ┌──────────────────┐    │
│  │   Signatures    │  │    Adapters     │  │   Teleprompters  │    │
│  │   (Pydantic)    │  │  Chat/JSON/XML  │  │   Optimizers     │    │
│  └─────────────────┘  └─────────────────┘  └──────────────────┘    │
├─────────────────────────────────────────────────────────────────────┤
│                        LM Client Layer                               │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │  LM → LangChain4j/Custom → OpenAI/Azure OpenAI              │    │
│  │  Caching (Caffeine), Retry (Resilience4j), Streaming        │    │
│  └─────────────────────────────────────────────────────────────┘    │
├─────────────────────────────────────────────────────────────────────┤
│                      Utilities & Infrastructure                      │
│  Settings (ThreadLocal), Callbacks, Usage Tracking, Serialization   │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 2. Detailed Technical Answers

### 2.1 Code Execution (ProgramOfThought/CodeAct) - Security Analysis

**What it does**: DSPy's `ProgramOfThought` module asks the LM to generate Python code, then **executes that code** to compute answers. This is powerful for math/data problems.

**How Python DSPy handles security**:
- Uses **Deno + Pyodide** sandbox (see `dspy/primitives/python_interpreter.py`)
- Deno runs with explicit permission flags (`--allow-read`, `--allow-net`, etc.)
- Code runs in WebAssembly-based Pyodide, isolated from the host system
- File system access is virtualized and explicitly mounted

**The Dangers**:

| Risk | Severity | Example |
|------|----------|---------|
| **Arbitrary code execution** | Critical | LM generates `os.system("rm -rf /")` |
| **Data exfiltration** | High | Code reads secrets, sends to external server |
| **Resource exhaustion** | Medium | Infinite loops, memory bombs |
| **Side effects** | Medium | Code modifies files, makes network calls |
| **Prompt injection** | High | User input manipulates generated code |

**Why this feature is useful**:
- **Mathematical reasoning**: LM writes code to compute complex calculations
- **Data processing**: Generate pandas/numpy code for analysis
- **Verified computation**: Code output is deterministic, unlike LM text

**Java Approach Options**:

**Option A: GraalJS Sandbox (Recommended)**
```java
// Use GraalVM's JavaScript engine with sandboxing
Context context = Context.newBuilder("js")
    .option("engine.WarnInterpreterOnly", "false")
    .allowIO(false)           // No file access
    .allowNativeAccess(false) // No native calls
    .allowCreateThread(false) // No threading
    .allowHostAccess(HostAccess.NONE) // No Java interop
    .build();

Value result = context.eval("js", generatedCode);
```
- Pros: Mature sandboxing, built into GraalVM
- Cons: JavaScript not Python (but LLMs handle both well)

**Option B: Separate JVM Process**
```java
// Spawn isolated JVM with SecurityManager
ProcessBuilder pb = new ProcessBuilder("java",
    "-Djava.security.manager",
    "-Djava.security.policy=sandbox.policy",
    "-jar", "executor.jar");
```
- Pros: Full isolation
- Cons: Overhead, complexity

**Option C: Defer/Optional Sub-module**
- Make `ProgramOfThought` a separate Maven module
- Users opt-in by adding the dependency
- Clearly document security implications

**My Recommendation**:
- **Phase 1-3**: Skip code execution entirely
- **Phase 4**: Implement as optional sub-module with GraalJS
- **Always**: Document security risks prominently, require explicit opt-in

### 2.2 Optimizer Dependencies Analysis

**BootstrapFewShot**:
- **No external optimization library needed**
- Pure algorithmic: samples examples, runs teacher, collects good traces
- ~270 LOC, straightforward to port

**GEPA** (Generalized Evolutionary Prompt Adaptation):
- **Depends on external `gepa` Python package** (https://github.com/gepa-ai/gepa)
- GEPA is an evolutionary optimizer using reflection to evolve prompts
- The `gepa` library itself is ~2000+ LOC
- **Options for Java**:
  1. **Port the `gepa` library to Java** (sub-project) - Full control
  2. **Use JNI/GraalPython** to call Python gepa - Complexity, defeats "pure Java"
  3. **Reimplement the algorithm** - gepa core is evolutionary search + LM-based reflection, feasible

**MIPROv2**:
- **Depends on `optuna`** (Bayesian hyperparameter optimization library)
- Uses Optuna's TPE (Tree-structured Parzen Estimator) sampler
- ~800 LOC in DSPy, but relies heavily on optuna's optimization
- **Options for Java**:
  1. **Use Tribuo** (Oracle's ML library) - has some optimization
  2. **Use Smile** (Statistical Machine Intelligence) - optimization utilities
  3. **Custom TPE implementation** - TPE is well-documented, ~500 LOC
  4. **Simplify to random/grid search first** - Get working, optimize later

**Recommended Priority**:
1. ✅ **BootstrapFewShot** - No dependencies, essential
2. ✅ **GEPA** - Port gepa library as sub-project (it's the "hot" optimizer)
3. ⏳ **MIPROv2** - Defer, implement with simplified sampler first

### 2.3 Maven vs Gradle

| Aspect | Maven | Gradle |
|--------|-------|--------|
| **Learning curve** | Lower (XML, declarative) | Higher (Groovy/Kotlin DSL) |
| **Build speed** | Slower | Faster (incremental, daemon) |
| **Flexibility** | Less (convention over config) | More (imperative scripting) |
| **IDE support** | Excellent | Excellent |
| **Industry adoption** | Very high | Growing (Android default) |
| **Multi-module projects** | Good | Better |
| **Dependency management** | Mature | Mature |
| **Play Framework** | Works via SBT/Maven | Works via plugins |

**Benefits of Gradle**:
- Faster incremental builds (matters for large projects)
- Kotlin DSL is more type-safe than XML
- Better for complex build logic
- Default for Android/Kotlin projects

**Benefits of Maven**:
- More "normal Java" - universally understood
- Simpler mental model for straightforward projects
- More examples/documentation available
- Your existing experience

**My Recommendation**: **Maven** for this project
- DSPy4J is a library, not a complex multi-module application (initially)
- "Normal Java" goal aligns with Maven
- Simpler for contributors to understand
- We can always migrate to Gradle later if needed

### 2.4 Virtual Threads vs CompletableFuture - Clarification

Let me clarify what I meant:

**Traditional Async (CompletableFuture)**:
```java
public CompletableFuture<Prediction> predictAsync(String question) {
    return CompletableFuture.supplyAsync(() -> {
        // This blocks a platform thread while waiting for HTTP response
        Response response = httpClient.send(request);
        return parsePrediction(response);
    }, executor);
}

// Usage - caller must handle futures
predict.predictAsync("What is 2+2?")
    .thenApply(pred -> processResult(pred))
    .exceptionally(ex -> handleError(ex));
```

**Virtual Threads (JDK 21+)**:
```java
public Prediction predict(String question) {
    // Looks synchronous, but when run on virtual thread:
    // - Thread is "parked" during HTTP wait (not blocking OS thread)
    // - Millions of concurrent calls possible
    Response response = httpClient.send(request);  // Blocks virtual thread, not platform thread
    return parsePrediction(response);
}

// Usage - simple sync API, but scales
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    List<Future<Prediction>> futures = questions.stream()
        .map(q -> executor.submit(() -> predict.predict(q)))
        .toList();
}
```

**The "simpler" argument**:
- API surface is synchronous (no `.thenApply()` chains)
- Error handling is try/catch (no `.exceptionally()`)
- Debugging shows normal stack traces
- Code reads top-to-bottom

**Why I recommend CompletableFuture for DSPy4J**:
1. **Your familiarity** - You're already comfortable with it
2. **Explicit async boundaries** - Clear about what's async
3. **Composability** - `.thenCombine()`, `.allOf()` etc. are powerful
4. **Compatibility** - Works with older JDKs if needed

**Hybrid approach** (what I'd suggest):
```java
public interface Predict {
    // Sync version (can be run on virtual thread for scaling)
    Prediction call(Map<String, Object> inputs);

    // Async version for explicit async patterns
    CompletableFuture<Prediction> callAsync(Map<String, Object> inputs);
}

// Implementation
public CompletableFuture<Prediction> callAsync(Map<String, Object> inputs) {
    return CompletableFuture.supplyAsync(() -> call(inputs), executor);
}
```

Users who want virtual threads can configure the executor:
```java
var executor = Executors.newVirtualThreadPerTaskExecutor();
dspy.configure(executor);
```

### 2.5 JUnit 5 - Confirmed

Yes, **JUnit 5 (Jupiter)** is the standard. We'll use:

```xml
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <version>5.10.0</version>
    <scope>test</scope>
</dependency>
```

Plus:
- **AssertJ** for fluent assertions
- **Mockito** for mocking LM calls
- **Testcontainers** (optional) for integration tests
- **WireMock** for mocking HTTP endpoints

---

## 3. Component Analysis

### 3.1 Core Primitives (Priority: HIGH)

| Component | Python LOC | Complexity | Java Equivalent Notes |
|-----------|------------|------------|----------------------|
| `Example` | ~200 | Medium | Use `Map<String, Object>` with fluent API or record-like class |
| `Prediction` | ~150 | Medium | Extends Example, add completion tracking |
| `BaseModule` | ~150 | Medium | Abstract class with visitor pattern for traversal |
| `Module` | ~220 | High | Metaclass → Use abstract base + factory pattern |
| `Parameter` | ~20 | Low | Marker interface |

**Python-Specific Challenge**: The `ProgramMeta` metaclass ensures `_base_init()` runs before `__init__`.
**Java Solution**: Use abstract class with final constructor that calls template methods, or use a factory pattern.

### 3.2 Signature System (Priority: HIGH)

| Component | Python LOC | Complexity | Java Equivalent Notes |
|-----------|------------|------------|----------------------|
| `Signature` | ~500 | Very High | Heavy Pydantic + metaclass usage |
| `Field` (InputField/OutputField) | ~100 | Medium | Annotation-based with builder |
| `SignatureMeta` | ~250 | Very High | Custom class creation at runtime |

**Python-Specific Challenges**:
1. **Pydantic integration**: JSON schema generation, validation, serialization
2. **Metaclass for dynamic class creation**: `Signature("input -> output")` creates a new class
3. **Frame introspection**: Auto-detecting custom types from caller's namespace
4. **AST parsing**: Parsing string signature syntax into typed fields

**Java Solutions**:
1. Use **Jackson** for JSON, validation via **Jakarta Bean Validation** (JSR-380)
2. **Hybrid approach**: Annotations for static, Builder for dynamic
3. No direct equivalent - require explicit type registration
4. Simple regex-based parsing for signature DSL

### 3.3 Prediction Modules (Priority: HIGH)

| Component | Python LOC | Complexity | Notes |
|-----------|------------|------------|-------|
| `Predict` | ~240 | Medium | Core module, uses signature + adapter |
| `ChainOfThought` | ~80 | Low | Extends Predict, adds reasoning field |
| `ReAct` | ~200 | Medium | Tool-using agent pattern |
| `CodeAct` | ~150 | Medium | Code execution variant (optional) |
| `ProgramOfThought` | ~150 | Medium | Generates executable code (optional) |
| `Refine` | ~100 | Low | Iterative refinement |
| `Parallel` | ~150 | Medium | Concurrent execution |
| `BestOfN` | ~100 | Low | Multiple sampling |

### 3.4 Adapters (Priority: HIGH)

| Component | Python LOC | Complexity | Notes |
|-----------|------------|------------|-------|
| `Adapter` (base) | ~300 | Medium | Template for LM interaction |
| `ChatAdapter` | ~300 | Medium | Default format with `[[ ## field ## ]]` markers |
| `JSONAdapter` | ~200 | Medium | JSON-based output parsing |
| `XMLAdapter` | ~150 | Medium | XML-based output parsing |
| `TwoStepAdapter` | ~100 | Low | Multi-step processing |

### 3.5 LM Client Layer (Priority: HIGH)

| Component | Python LOC | Complexity | Notes |
|-----------|------------|------------|-------|
| `LM` | ~400 | High | Main LM wrapper |
| `BaseLM` | ~100 | Low | Abstract interface |
| `Provider` | ~150 | Medium | Provider-specific logic |
| `Cache` | ~200 | Medium | Request caching |
| `Embedder` | ~150 | Medium | Embedding client |

**Strategy**: Use LangChain4j for the heavy lifting, wrap with DSPy4J interface

### 3.6 Teleprompters/Optimizers (Priority: MEDIUM)

| Component | Python LOC | Complexity | External Deps | Priority |
|-----------|------------|------------|---------------|----------|
| `Teleprompter` (base) | ~50 | Low | None | Phase 3 |
| `LabeledFewShot` | ~100 | Low | None | Phase 3 |
| `BootstrapFewShot` | ~270 | Medium | None | Phase 3 |
| `KNNFewShot` | ~150 | Medium | Embeddings | Phase 3 |
| **`GEPA`** | ~600 | Very High | `gepa` library | **Phase 3-4** |
| `MIPROv2` | ~800 | High | `optuna` | Phase 4 |
| `COPRO` | ~300 | Medium | None | Phase 4 |
| `BetterTogether` | ~200 | Medium | None | Phase 4 |
| `SIMBA` | ~400 | High | None | Phase 4 |
| `BootstrapFinetune` | ~250 | Medium | Provider APIs | Phase 5 |

---

## 4. Dependencies Mapping

| Python Dependency | Purpose | Java Replacement |
|------------------|---------|------------------|
| `litellm` | Multi-provider LLM client | **LangChain4j** |
| `pydantic` | Validation, serialization | Jackson + Jakarta Validation |
| `openai` | OpenAI API | LangChain4j OpenAI module |
| `anthropic` | Claude API | LangChain4j Anthropic module |
| `optuna` | Hyperparameter optimization | Custom TPE or Smile/Tribuo |
| `diskcache` | Disk-based caching | Caffeine + custom disk layer |
| `cloudpickle` | Serialization | Jackson or Kryo |
| `tenacity` | Retry logic | Resilience4j |
| `tqdm` | Progress bars | ProgressBar (me.tongfei) |
| `numpy` | Numerical arrays | Primitive arrays or Nd4j |
| `xxhash` | Fast hashing | xxHash4j |
| `regex` | Enhanced regex | Java Pattern |
| `json-repair` | JSON fixing | Custom implementation |
| `gepa` | GEPA optimizer | **Port as sub-project** |

---

## 5. Proposed Package Structure

```
dspy4j/
├── pom.xml (parent)
├── dspy4j-core/
│   ├── pom.xml
│   └── src/main/java/com/dspy4j/
│       ├── core/
│       │   ├── Example.java
│       │   ├── Prediction.java
│       │   ├── Module.java
│       │   ├── BaseModule.java
│       │   └── Parameter.java
│       ├── signatures/
│       │   ├── Signature.java
│       │   ├── SignatureBuilder.java
│       │   ├── SignatureParser.java
│       │   ├── Field.java
│       │   ├── InputField.java (annotation)
│       │   └── OutputField.java (annotation)
│       ├── predict/
│       │   ├── Predict.java
│       │   ├── ChainOfThought.java
│       │   ├── ReAct.java
│       │   ├── Refine.java
│       │   ├── Parallel.java
│       │   └── BestOfN.java
│       ├── adapters/
│       │   ├── Adapter.java
│       │   ├── ChatAdapter.java
│       │   ├── JsonAdapter.java
│       │   └── XmlAdapter.java
│       ├── clients/
│       │   ├── LM.java
│       │   ├── BaseLM.java
│       │   ├── LMConfig.java
│       │   └── Cache.java
│       ├── evaluate/
│       │   ├── Evaluator.java
│       │   └── Metrics.java
│       └── utils/
│           ├── Settings.java
│           ├── Callbacks.java
│           └── Hasher.java
├── dspy4j-optimizers/
│   ├── pom.xml
│   └── src/main/java/com/dspy4j/optimizers/
│       ├── Optimizer.java
│       ├── LabeledFewShot.java
│       ├── BootstrapFewShot.java
│       ├── KNNFewShot.java
│       └── MIPROv2.java (later)
├── dspy4j-gepa/  (sub-project for GEPA)
│   ├── pom.xml
│   └── src/main/java/com/dspy4j/gepa/
│       ├── GEPA.java
│       ├── GEPAResult.java
│       └── evolution/
│           ├── Proposer.java
│           └── Selector.java
├── dspy4j-sandbox/  (optional: code execution)
│   ├── pom.xml
│   └── src/main/java/com/dspy4j/sandbox/
│       ├── CodeExecutor.java
│       ├── ProgramOfThought.java
│       └── CodeAct.java
└── dspy4j-langchain4j/  (LangChain4j integration)
    ├── pom.xml
    └── src/main/java/com/dspy4j/langchain4j/
        ├── LangChain4jLM.java
        └── LangChain4jProvider.java
```

---

## 6. Phased Implementation Plan

### Phase 1: Core Foundation (Weeks 1-4)
**Goal**: Minimal viable DSPy - can run `Predict` with signatures

1. **Project Setup**
   - [ ] Maven multi-module project structure
   - [ ] CI/CD with GitHub Actions
   - [ ] JUnit 5 + AssertJ + Mockito setup

2. **Core Primitives**
   - [ ] `Example` - Dictionary-like data container
   - [ ] `Prediction` - LM output container
   - [ ] `BaseModule` - Module traversal infrastructure
   - [ ] `Module` - Main module class with template methods

3. **Signature System (Hybrid)**
   - [ ] `@InputField`, `@OutputField` annotations
   - [ ] `Signature` interface + implementation
   - [ ] `SignatureBuilder` for dynamic creation
   - [ ] `SignatureParser` - Parse "input -> output" strings

4. **LM Client (OpenAI/Azure)**
   - [ ] `BaseLM` interface
   - [ ] `LM` implementation using LangChain4j
   - [ ] Caffeine-based caching layer

5. **Adapters**
   - [ ] `Adapter` base class
   - [ ] `ChatAdapter` - Default implementation

6. **Settings & Utilities**
   - [ ] `Settings` - ThreadLocal-based context
   - [ ] Basic callback system

**Deliverable**:
```java
var predict = new Predict(Signature.parse("question -> answer"));
var result = predict.call(Map.of("question", "What is 2+2?"));
System.out.println(result.get("answer")); // "4"
```

### Phase 2: Prediction Modules (Weeks 5-8)
**Goal**: All major prediction strategies working

1. **Prediction Modules**
   - [ ] `ChainOfThought` - Add reasoning field
   - [ ] `ReAct` - Tool-using agent (with tool interface)
   - [ ] `Refine` - Iterative refinement
   - [ ] `Parallel` - Concurrent execution
   - [ ] `BestOfN` - Multiple sampling

2. **Additional Adapters**
   - [ ] `JsonAdapter` - JSON output parsing
   - [ ] `XmlAdapter` - XML output parsing

3. **Enhanced LM Client**
   - [ ] Resilience4j retry logic
   - [ ] Streaming support (CompletableFuture-based)
   - [ ] Usage tracking

**Deliverable**: ChainOfThought, ReAct patterns working

### Phase 3: Optimization (Weeks 9-14)
**Goal**: Core optimizers working, including GEPA

1. **Basic Optimizers**
   - [ ] `Optimizer` base class (Teleprompter equivalent)
   - [ ] `LabeledFewShot` - Simple labeled examples
   - [ ] `BootstrapFewShot` - Core few-shot bootstrapping
   - [ ] `KNNFewShot` - K-nearest neighbor retrieval

2. **GEPA (Sub-project)**
   - [ ] Port `gepa` core evolutionary algorithm
   - [ ] `GEPA` optimizer integration
   - [ ] Reflection-based prompt evolution

3. **Evaluation Framework**
   - [ ] `Evaluator` class
   - [ ] Standard metrics (EM, F1, semantic similarity)

4. **Serialization**
   - [ ] State save/load for modules (Jackson-based)
   - [ ] Compiled program persistence

**Deliverable**: BootstrapFewShot and GEPA optimization working

### Phase 4: Advanced Features (Weeks 15-20)
**Goal**: Feature parity with Python DSPy

1. **MIPROv2 Optimizer**
   - [ ] Custom TPE sampler implementation
   - [ ] Full MIPROv2 port

2. **Other Optimizers**
   - [ ] `COPRO` - Co-adaptation
   - [ ] `BetterTogether` - Ensemble optimization
   - [ ] `SIMBA` - Prompt evolution

3. **Retrievers** (if needed)
   - [ ] `Embeddings` retriever
   - [ ] Vector DB integrations

4. **Code Execution (Optional Sub-module)**
   - [ ] GraalJS sandbox
   - [ ] `ProgramOfThought` (JavaScript-based)
   - [ ] Security documentation

### Phase 5: Polish & Production (Weeks 21-24)
**Goal**: Production-ready library

1. **Performance optimization**
2. **Comprehensive testing** (aim for 80%+ coverage)
3. **Documentation** (Javadoc + user guide)
4. **Play Framework integration examples**
5. **Maven Central publication**

---

## 7. Finalized Technical Decisions

### 7.1 Signature System: Hybrid Approach ✓

**Static (Annotation-based)**:
```java
@Signature(instructions = "Answer the question based on context")
public interface QASignature {
    @InputField(desc = "The question to answer")
    String question();

    @InputField(desc = "Context to use")
    String context();

    @OutputField(desc = "The answer")
    String answer();
}

var predict = new Predict(QASignature.class);
```

**Dynamic (Builder-based)**:
```java
var sig = Signature.builder()
    .input("question", String.class, "The question to answer")
    .input("context", String.class, "Context to use")
    .output("answer", String.class, "The answer")
    .instructions("Answer the question based on context")
    .build();

var predict = new Predict(sig);
```

**String parsing (convenience)**:
```java
var sig = Signature.parse("question, context -> answer");
var predict = new Predict(sig);
```

### 7.2 LM Provider: LangChain4j Wrapper ✓

```java
// Use LangChain4j for the heavy lifting
public class LangChain4jLM implements BaseLM {
    private final ChatLanguageModel model;

    public LangChain4jLM(String modelName) {
        this.model = OpenAiChatModel.builder()
            .apiKey(System.getenv("OPENAI_API_KEY"))
            .modelName(modelName)
            .build();
    }

    // For Azure
    public static LangChain4jLM azure(String deploymentName, String endpoint) {
        var model = AzureOpenAiChatModel.builder()
            .apiKey(System.getenv("AZURE_OPENAI_API_KEY"))
            .endpoint(endpoint)
            .deploymentName(deploymentName)
            .build();
        return new LangChain4jLM(model);
    }
}
```

### 7.3 Async Model: CompletableFuture ✓

```java
public interface Predict {
    // Synchronous (can run on virtual threads for scaling)
    Prediction call(Map<String, Object> inputs);

    // Asynchronous
    CompletableFuture<Prediction> callAsync(Map<String, Object> inputs);

    // Batch (uses configured executor)
    List<Prediction> batch(List<Example> examples);
    CompletableFuture<List<Prediction>> batchAsync(List<Example> examples);
}
```

### 7.4 Testing Strategy ✓

```xml
<!-- pom.xml test dependencies -->
<dependencies>
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <version>5.10.0</version>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.assertj</groupId>
        <artifactId>assertj-core</artifactId>
        <version>3.24.2</version>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.mockito</groupId>
        <artifactId>mockito-core</artifactId>
        <version>5.5.0</version>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.wiremock</groupId>
        <artifactId>wiremock</artifactId>
        <version>3.3.1</version>
        <scope>test</scope>
    </dependency>
</dependencies>
```

---

## 8. Risk Assessment

| Risk | Impact | Mitigation |
|------|--------|------------|
| GEPA library complexity | High | Dedicate time, may simplify initial version |
| LangChain4j API changes | Medium | Abstract behind our interface |
| MIPROv2 optuna dependency | Medium | Implement simplified TPE first |
| Code execution security | High | Make it optional, sandbox thoroughly |
| Performance vs Python | Medium | Profile early, optimize hot paths |
| Test coverage | Medium | Enforce coverage thresholds in CI |

---

## 9. Success Criteria

### Milestone 1 (Phase 1 Complete)
- [ ] `Predict` module works with OpenAI/Azure
- [ ] Both annotation and builder signatures work
- [ ] ChatAdapter produces valid prompts
- [ ] 70%+ test coverage

### Milestone 2 (Phase 2 Complete)
- [ ] `ChainOfThought` example runs
- [ ] `ReAct` agent with tools works
- [ ] Streaming responses work

### Milestone 3 (Phase 3 Complete)
- [ ] `BootstrapFewShot` optimization works
- [ ] `GEPA` optimizer works
- [ ] Programs can be saved/loaded
- [ ] 80%+ test coverage

### Milestone 4 (Phase 4 Complete)
- [ ] Feature parity with core Python DSPy
- [ ] `MIPROv2` works
- [ ] Play Framework integration documented
- [ ] Production-ready for OMQ integration

---

## 10. Next Steps

1. ✅ **Technical decisions finalized**
2. **Set up Maven project structure**
3. **Create GitHub repository** (or directory in existing repo)
4. **Implement Phase 1 core primitives**
5. **Set up CI/CD pipeline**
6. **Create first integration test with OpenAI**

---

*Document Version: 2.0*
*Date: 2024*
*Author: Claude Code Analysis*
*Status: Decisions Finalized*
