# DSPy4J: Java Porting Plan

## Executive Summary

DSPy is a framework for programming language models declaratively, providing:
- **Signatures**: Type-safe input/output specifications for LM tasks
- **Modules**: Composable building blocks (Predict, ChainOfThought, ReAct, etc.)
- **Optimizers (Teleprompters)**: Algorithms to automatically improve prompts and demonstrations
- **Adapters**: Format converters between DSPy and various LM APIs

**Scope**: ~135 Python files, ~24,000 lines of code in the core `dspy` package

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
│  │  LM → LiteLLM → OpenAI/Anthropic/Azure/etc.                 │    │
│  │  Caching (diskcache), Retry (tenacity), Streaming           │    │
│  └─────────────────────────────────────────────────────────────┘    │
├─────────────────────────────────────────────────────────────────────┤
│                      Utilities & Infrastructure                      │
│  Settings (thread-local), Callbacks, Usage Tracking, Serialization  │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 2. Component Analysis

### 2.1 Core Primitives (Priority: HIGH)

| Component | Python LOC | Complexity | Java Equivalent Notes |
|-----------|------------|------------|----------------------|
| `Example` | ~200 | Medium | Use `Map<String, Object>` with fluent API or record-like class |
| `Prediction` | ~150 | Medium | Extends Example, add completion tracking |
| `BaseModule` | ~150 | Medium | Abstract class with visitor pattern for traversal |
| `Module` | ~220 | High | Metaclass → Use abstract base + factory pattern |
| `Parameter` | ~20 | Low | Marker interface |

**Python-Specific Challenge**: The `ProgramMeta` metaclass ensures `_base_init()` runs before `__init__`.
**Java Solution**: Use abstract class with final constructor that calls template methods, or use a factory pattern.

### 2.2 Signature System (Priority: HIGH)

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
1. Use **Jackson** or **Gson** for JSON, validation via **Jakarta Bean Validation** (JSR-380)
2. Use **Builder pattern** + generics, or bytecode generation (ByteBuddy) for dynamic signatures
3. No direct equivalent - require explicit type registration
4. Use simple string parsing or ANTLR for signature DSL

### 2.3 Prediction Modules (Priority: HIGH)

| Component | Python LOC | Complexity | Notes |
|-----------|------------|------------|-------|
| `Predict` | ~240 | Medium | Core module, uses signature + adapter |
| `ChainOfThought` | ~80 | Low | Extends Predict, adds reasoning field |
| `ReAct` | ~200 | Medium | Tool-using agent pattern |
| `CodeAct` | ~150 | Medium | Code execution variant |
| `ProgramOfThought` | ~150 | Medium | Generates executable code |
| `Refine` | ~100 | Low | Iterative refinement |
| `Parallel` | ~150 | Medium | Concurrent execution |
| `BestOfN` | ~100 | Low | Multiple sampling |

**Implementation Note**: These are mostly straightforward OOP with template method patterns.

### 2.4 Adapters (Priority: HIGH)

| Component | Python LOC | Complexity | Notes |
|-----------|------------|------------|-------|
| `Adapter` (base) | ~300 | Medium | Template for LM interaction |
| `ChatAdapter` | ~300 | Medium | Default format with `[[ ## field ## ]]` markers |
| `JSONAdapter` | ~200 | Medium | JSON-based output parsing |
| `XMLAdapter` | ~150 | Medium | XML-based output parsing |
| `TwoStepAdapter` | ~100 | Low | Multi-step processing |

**Key Responsibility**: Convert Signature → LM messages, Parse LM output → typed fields

### 2.5 LM Client Layer (Priority: HIGH)

| Component | Python LOC | Complexity | Notes |
|-----------|------------|------------|-------|
| `LM` | ~400 | High | Main LM wrapper using LiteLLM |
| `BaseLM` | ~100 | Low | Abstract interface |
| `Provider` | ~150 | Medium | Provider-specific logic |
| `Cache` | ~200 | Medium | Request caching with diskcache |
| `Embedder` | ~150 | Medium | Embedding client |

**Major Dependency**: LiteLLM (Python multi-provider abstraction)

**Java Alternatives**:
- **LangChain4j**: Java equivalent with multi-provider support
- **OpenAI Java SDK**: Official OpenAI client
- **Custom HTTP clients**: Using OkHttp or Java HTTP Client for direct API calls

### 2.6 Teleprompters/Optimizers (Priority: MEDIUM)

| Component | Python LOC | Complexity | Notes |
|-----------|------------|------------|-------|
| `Teleprompter` (base) | ~50 | Low | Abstract optimizer |
| `BootstrapFewShot` | ~270 | Medium | Core few-shot bootstrapping |
| `LabeledFewShot` | ~100 | Low | Simple labeled examples |
| `MIPROv2` | ~500 | High | Multi-stage instruction proposal |
| `SIMBA` | ~400 | High | Prompt evolution |
| `GEPA` | ~600 | Very High | External dependency (gepa library) |
| `COPRO` | ~300 | Medium | Co-adaptation |
| `BetterTogether` | ~200 | Medium | Ensemble optimization |
| `BootstrapFinetune` | ~250 | Medium | Fine-tuning support |

**Note**: GEPA depends on external `gepa` library - may need separate sub-project

### 2.7 Utilities (Priority: MEDIUM-LOW)

| Component | Notes |
|-----------|-------|
| `Settings` | Thread-local configuration using `contextvars` → Java ThreadLocal |
| `Callbacks` | Event hooks → Java functional interfaces |
| `Hasher` | xxhash-based → Use xxHash4j |
| `Caching` | diskcache → Caffeine or Ehcache |
| `Parallelizer` | ThreadPoolExecutor → Java ExecutorService |
| `Serialization` | cloudpickle → Jackson/Kryo |

---

## 3. Python-to-Java Translation Patterns

### 3.1 Metaclass → Factory/Builder Pattern

**Python**:
```python
class ProgramMeta(type):
    def __call__(cls, *args, **kwargs):
        obj = cls.__new__(cls)
        Module._base_init(obj)
        cls.__init__(obj, *args, **kwargs)
        return obj
```

**Java**:
```java
public abstract class Module {
    // Template method pattern
    protected Module() {
        baseInit();  // Called before subclass constructor body
    }

    private void baseInit() {
        this.callbacks = new ArrayList<>();
        this.history = new ArrayList<>();
    }

    public abstract Prediction forward(Map<String, Object> inputs);
}
```

### 3.2 Pydantic Signatures → Java Annotations + Builder

**Python**:
```python
class QA(dspy.Signature):
    question: str = InputField()
    answer: str = OutputField()
```

**Java**:
```java
@Signature(instructions = "Answer the question")
public interface QA {
    @InputField(desc = "The question to answer")
    String question();

    @OutputField(desc = "The answer")
    String answer();
}

// Or builder-based:
Signature qa = Signature.builder()
    .input("question", String.class)
    .output("answer", String.class)
    .instructions("Answer the question")
    .build();
```

### 3.3 Dynamic Signature Creation

**Python**:
```python
sig = dspy.Signature("question, context -> answer")
```

**Java Options**:

**Option A - Runtime parsing (simpler)**:
```java
Signature sig = Signature.parse("question, context -> answer");
// Returns a Signature object with Map<String, FieldInfo>
```

**Option B - ByteBuddy (dynamic class generation)**:
```java
Class<?> sigClass = new ByteBuddy()
    .subclass(Signature.class)
    .annotateType(AnnotationDescription.Builder.ofType(SignatureDef.class)
        .define("inputs", new String[]{"question", "context"})
        .define("outputs", new String[]{"answer"})
        .build())
    .make()
    .load(getClassLoader())
    .getLoaded();
```

### 3.4 contextvars → ThreadLocal + Context

**Python**:
```python
# Using contextvars for async-safe thread-local storage
thread_local_overrides: ContextVar = ContextVar('thread_local_overrides', default={})

with settings.context(lm=my_lm):
    result = module(input)
```

**Java**:
```java
public class Settings {
    private static final ThreadLocal<SettingsContext> context =
        ThreadLocal.withInitial(SettingsContext::new);

    public static <T> T withContext(SettingsContext ctx, Supplier<T> action) {
        SettingsContext previous = context.get();
        try {
            context.set(ctx);
            return action.get();
        } finally {
            context.set(previous);
        }
    }
}
```

### 3.5 **kwargs → Builder/Config objects

**Python**:
```python
def __init__(self, signature, **config):
    self.config = config
```

**Java**:
```java
public class PredictConfig {
    private final Double temperature;
    private final Integer maxTokens;
    // ... builder pattern
}

public Predict(Signature signature, PredictConfig config) {
    this.config = config;
}
```

---

## 4. Dependencies Mapping

| Python Dependency | Purpose | Java Replacement |
|------------------|---------|------------------|
| `litellm` | Multi-provider LLM client | LangChain4j, OpenAI Java SDK, or custom |
| `pydantic` | Validation, serialization | Jackson + Jakarta Validation |
| `openai` | OpenAI API | OpenAI Java SDK |
| `anthropic` | Claude API | Anthropic Java SDK |
| `optuna` | Hyperparameter optimization | Optuna4J (limited) or custom |
| `diskcache` | Disk-based caching | Caffeine + custom disk layer |
| `cloudpickle` | Serialization | Kryo, Jackson, or Java Serialization |
| `tenacity` | Retry logic | Resilience4j or Failsafe |
| `tqdm` | Progress bars | ProgressBar for Java |
| `numpy` | Numerical arrays | Nd4j or primitive arrays |
| `xxhash` | Fast hashing | xxHash4j |
| `regex` | Enhanced regex | Java Pattern (may need extension) |
| `json-repair` | JSON fixing | Custom implementation |
| `gepa` | GEPA optimizer | Needs porting (sub-project) |

---

## 5. Proposed Package Structure

```
com.dspy4j/
├── core/
│   ├── Example.java
│   ├── Prediction.java
│   ├── Module.java
│   ├── BaseModule.java
│   └── Parameter.java
├── signatures/
│   ├── Signature.java
│   ├── SignatureBuilder.java
│   ├── SignatureParser.java
│   ├── Field.java
│   ├── InputField.java
│   └── OutputField.java
├── predict/
│   ├── Predict.java
│   ├── ChainOfThought.java
│   ├── ReAct.java
│   ├── CodeAct.java
│   ├── ProgramOfThought.java
│   ├── Refine.java
│   ├── Parallel.java
│   └── BestOfN.java
├── adapters/
│   ├── Adapter.java
│   ├── ChatAdapter.java
│   ├── JsonAdapter.java
│   └── XmlAdapter.java
├── clients/
│   ├── LM.java
│   ├── BaseLM.java
│   ├── Provider.java
│   ├── OpenAIProvider.java
│   ├── AnthropicProvider.java
│   └── Cache.java
├── optimizers/  (teleprompters)
│   ├── Optimizer.java
│   ├── BootstrapFewShot.java
│   ├── LabeledFewShot.java
│   ├── MIPROv2.java
│   └── ...
├── retrievers/
│   ├── Retriever.java
│   ├── EmbeddingsRetriever.java
│   └── ...
├── evaluate/
│   ├── Evaluator.java
│   └── Metrics.java
├── streaming/
│   └── StreamListener.java
└── utils/
    ├── Settings.java
    ├── Callbacks.java
    ├── Hasher.java
    └── Serialization.java
```

---

## 6. Phased Implementation Plan

### Phase 1: Core Foundation (Weeks 1-4)
**Goal**: Minimal viable DSPy - can run `Predict` with signatures

1. **Core Primitives**
   - [ ] `Example` - Dictionary-like data container
   - [ ] `Prediction` - LM output container
   - [ ] `BaseModule` - Module traversal infrastructure
   - [ ] `Module` - Main module class with template methods

2. **Signature System (Basic)**
   - [ ] `Field`, `InputField`, `OutputField`
   - [ ] `Signature` - Basic implementation with builder
   - [ ] `SignatureParser` - Parse "input -> output" strings

3. **LM Client (Single Provider)**
   - [ ] `BaseLM` interface
   - [ ] `LM` - OpenAI implementation first
   - [ ] Basic caching layer

4. **Adapters**
   - [ ] `Adapter` base class
   - [ ] `ChatAdapter` - Default implementation

5. **Settings**
   - [ ] Thread-local settings with context support

**Deliverable**: Can execute `Predict("question -> answer").call(question: "What is 2+2?")`

### Phase 2: Prediction Modules (Weeks 5-8)
**Goal**: All major prediction strategies working

1. **Prediction Modules**
   - [ ] `ChainOfThought`
   - [ ] `ReAct` (requires tool support)
   - [ ] `ProgramOfThought`
   - [ ] `Refine`
   - [ ] `Parallel`
   - [ ] `BestOfN`

2. **Additional Adapters**
   - [ ] `JsonAdapter`
   - [ ] `XmlAdapter`

3. **Enhanced LM Client**
   - [ ] Multi-provider support (Anthropic, Azure)
   - [ ] Retry logic (Resilience4j)
   - [ ] Streaming support

4. **Utilities**
   - [ ] Callback system
   - [ ] Usage tracking

**Deliverable**: ChainOfThought, ReAct patterns working with multiple LM providers

### Phase 3: Optimization (Weeks 9-14)
**Goal**: Core optimizers working

1. **Basic Optimizers**
   - [ ] `LabeledFewShot`
   - [ ] `BootstrapFewShot`
   - [ ] `KNNFewShot`

2. **Advanced Optimizers**
   - [ ] `MIPROv2`
   - [ ] `COPRO`
   - [ ] `BetterTogether`

3. **Evaluation Framework**
   - [ ] `Evaluate` class
   - [ ] Standard metrics (EM, F1)

4. **Serialization**
   - [ ] State save/load for modules
   - [ ] Compiled program persistence

**Deliverable**: Can compile/optimize DSPy programs

### Phase 4: Advanced Features (Weeks 15-20)
**Goal**: Feature parity with Python DSPy

1. **Retrievers**
   - [ ] `Embeddings` retriever
   - [ ] Vector DB integrations

2. **Advanced Optimizers**
   - [ ] `SIMBA`
   - [ ] `GEPA` (may be separate sub-project)
   - [ ] `BootstrapFinetune`

3. **Code Execution**
   - [ ] `PythonInterpreter` equivalent (GraalJS for JavaScript?)
   - [ ] `CodeAct` with safe execution

4. **Datasets**
   - [ ] DataLoader infrastructure
   - [ ] Standard dataset loaders

### Phase 5: Polish & Production (Weeks 21-24)
**Goal**: Production-ready library

1. **Performance optimization**
2. **Comprehensive testing**
3. **Documentation**
4. **Play Framework integration examples**
5. **Maven Central publication**

---

## 7. Key Technical Decisions Needed

### 7.1 Signature System Approach

**Option A: Interface + Annotations (Static)**
```java
@Signature
public interface QASignature {
    @InputField String question();
    @OutputField String answer();
}
```
- Pros: Type-safe, IDE support, compile-time validation
- Cons: No dynamic creation, requires pre-defined interfaces

**Option B: Builder Pattern (Dynamic)**
```java
Signature sig = Signature.of("question", "context").returns("answer");
```
- Pros: Flexible, matches Python API closely
- Cons: Less type safety, runtime errors

**Option C: Hybrid**
- Support both approaches
- Recommended for maximum flexibility

### 7.2 LM Provider Abstraction

**Option A: Use LangChain4j**
- Pros: Mature, multi-provider, active community
- Cons: Additional dependency, may not match DSPy's exact needs

**Option B: Build custom abstraction**
- Pros: Full control, DSPy-optimized
- Cons: More work, reinventing wheel

**Recommendation**: Start with custom minimal abstraction, consider LangChain4j integration later

### 7.3 Async Support

**Option A: Java CompletableFuture**
```java
CompletableFuture<Prediction> predict(String input);
```

**Option B: Project Reactor (Reactive)**
```java
Mono<Prediction> predict(String input);
```

**Option C: Virtual Threads (JDK 21)**
```java
// Sync API that scales with virtual threads
Prediction predict(String input);  // Just use virtual threads
```

**Recommendation**: Virtual Threads for JDK 21+ - simpler API, better matches Python's async/await

---

## 8. Risk Assessment

| Risk | Impact | Mitigation |
|------|--------|------------|
| Pydantic complexity | High | Start with simplified validation, iterate |
| Metaclass patterns | Medium | Use factory + template patterns |
| LiteLLM dependency | High | Abstract early, support major providers first |
| Dynamic typing in Python | Medium | Use `Object` + runtime checks where needed |
| GEPA external dependency | Medium | Defer to sub-project |
| Performance parity | Medium | Profile early, optimize hot paths |
| Test coverage | Medium | Port Python tests as we go |

---

## 9. Success Criteria

### Milestone 1 (Phase 1 Complete)
- [ ] Basic Predict module works with OpenAI
- [ ] Signature parsing from strings
- [ ] ChatAdapter produces valid prompts

### Milestone 2 (Phase 2 Complete)
- [ ] ChainOfThought example runs
- [ ] ReAct agent with tools works
- [ ] Multiple LM providers supported

### Milestone 3 (Phase 3 Complete)
- [ ] BootstrapFewShot optimization works
- [ ] Programs can be saved/loaded
- [ ] Evaluation framework functional

### Milestone 4 (Phase 4 Complete)
- [ ] Feature parity with core Python DSPy
- [ ] Play Framework integration documented
- [ ] Production-ready for OMQ integration

---

## 10. Questions for Clarification

1. **Priority providers**: Which LM providers are most important? (OpenAI, Anthropic, Azure, local models?)

2. **Code execution**: Do you need `CodeAct`/`ProgramOfThought` that executes generated code? Security considerations?

3. **Optimizers priority**: Which optimizers are most important for your use case? (BootstrapFewShot is core, MIPROv2/GEPA are advanced)

4. **Streaming**: Is streaming LM responses important for your Play-based servers?

5. **Existing infrastructure**: Do you have existing LM client code we should integrate with?

6. **Build system**: Maven or Gradle preference?

7. **Testing**: JUnit 5? What test coverage expectations?

---

## 11. Next Steps

1. **Finalize technical decisions** (Section 7)
2. **Set up project structure** with build system
3. **Begin Phase 1 implementation**
4. **Establish CI/CD pipeline**
5. **Create integration tests with real LMs**

---

*Document Version: 1.0*
*Date: 2024*
*Author: Claude Code Analysis*
