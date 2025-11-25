# 🦊 Lynx Programming Language

Lynx is an experimental, multi-paradigm programming language written in C++.  
It explores the fusion of **Object-Oriented Programming (OOP)** and **Functional Programming (FP)** through modern compiler technologies, JIT execution, and automatic memory management.

---

## 🚀 Vision

Lynx aims to create a developer-friendly, expressive, and scalable language by:
- Combining OOP and FP in one coherent model  
- Prioritizing clarity, maintainability, and safety  
- Leveraging JIT compilation for modern runtime performance  
- Providing automatic memory management through **Boehm GC**  
- Remaining fully cross-platform

---

## 🧩 Current Features

### ✔️ Implemented
- Encapsulation, Abstraction, Composition, Aggregation  
- Classes, Interfaces, Enums, Mixins  
- Runtime type foundation  
- Experimental JIT integration  

### 🔧 In Progress
- Functional features (immutability, lambdas, pattern matching)  
- Expanded standard library  
- Compiler/runtime optimizations  
- REPL and scripting support  

--

## 🛠 Requirements

- **C++23**  
- **CMake 3.26+**  
- **Boehm Garbage Collector**  
- *(Optional)* LLVM or compatible JIT backend  

---

## 📚 References & Credits

- Flex & Bison C++ Examples  
- LLVM Developer Meeting Resources  
- GNU Bison Manual  
- C++ Core Guidelines  
- Poco Project  
- Compiler Explorer  
- LSP Documentation  
- Boehm Garbage Collector  
- Skia Graphics API  
- And many more open technical resources  

---


## 🧪 CLI Commands

Create a new project:

```
make cli ARGS="create --project toy --type window"
```

Generate a new module:

```
make cli ARGS="generate --subcommand module --name chat --project ./toy"
```

---

## Execution Pipeline
```
 +-----------------------+
  |   System Modules      |
  |  (SystemModuleLoader) |
  +-----------+-----------+
            |
              v
  +-----------------------+
  |   LLVM Initialization |
  | (initializeLLVM())    |
  +-----------+-----------+
              |
              v
  +-----------------------+
  |    Load Sources       |
  |  (loadSources())      |
  +-----------+-----------+
              |
              v
  +-----------------------+
  |   Parse Sources       |
  |  (parseSource())      |
  +-----------+-----------+
              |
              v
  +-----------------------+
  | Semantic Analysis     |
  |  (analyzeSource())    |
  +-----------+-----------+
              |
              v
  +-----------------------+
  |   IR Generation       |
  |  (generateIR())       |
  |  - CoreManager init   |
  |    (MemoryManager,    |
  |     GC, Threads,      |
  |     Scheduler,        |
  |     Interop, Bindings)|
  +-----------+-----------+
              |
              v
  +-----------------------+
  |       Linking         |
  |   (linking())         |
  +-----------+-----------+
              |
              v
  +-----------------------+
  |      LTO Phase        |
  |  (performLTO())       |
  +-----------+-----------+
              |
              v
  +-----------------------+
  |     JIT Execution     |
  |   (executeJIT())      |
  |  - Runtime allocation |
  |  - GC & dashboard    |
  |  - MemoryManager leak |
  |    reporting          |
  +-----------+-----------+
              |
              v
  +-----------------------+
  |      Shutdown         |
  |  (CoreManager,        |
  |   threads, scheduler, |
  |   GC dashboard stop)  |
  +-----------------------+
```
-------