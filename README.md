# BeGoHo Java Self-Teaching Engine

[![CI](https://github.com/kshitija-begoho/begoho-self-teaching-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/kshitija-begoho/begoho-self-teaching-engine/actions/workflows/ci.yml)

**A modular Spring Boot engine that teaches Java by letting learners build real code: you describe a structure, the engine validates it against Java's language rules, generates the source file, and explains the rule behind it.**

> Status: **MVP.** Lesson 1, "Build a Java source file," works end to end (UI → REST API → validation → code generation). More lessons follow the same pipeline.

---

## How it works

Each lesson is a **validate → generate → teach** loop:

```mermaid
flowchart LR
    L["Learner<br/>(Web UI / React)"] -->|"POST /v1/file-structure/generate"| C[FileStructureController]
    C --> V{FileStructureValidator}
    V -- "rule broken" --> E["400 + precise error<br/>e.g. 'Only one public class per file'"]
    V -- valid --> G[CodeGenerationService]
    G --> F[("generated-files/&lt;Name&gt;.java")]
    G --> R["200: fileName + generated code + lesson"]
```

**Lesson 1** covers the rules every Java developer learns the hard way:

- A file can hold several top-level classes, but **only one can be `public`**.
- When a public class exists, **the file name must match it** (`Payment.java` → `public class Payment`).
- Top-level classes can only be `public` or package-private.
- Class names must be valid Java identifiers and not reserved keywords (including `record`, `sealed`, `permits` and the module keywords).
- An optional `public static void main(String[] args)` entry point.

## Example

```http
POST /v1/file-structure/generate
Content-Type: application/json

{
  "fileName": "Payment.java",
  "structures": [
    { "accessModifier": "public", "className": "Payment", "isMain": true },
    { "accessModifier": "",       "className": "PaymentHelper" }
  ]
}
```

Response:

```json
{
  "success": true,
  "fileName": "Payment.java",
  "generatedCode": "public class Payment {\n    public static void main(String[] args) {\n ... }\n}\nclass PaymentHelper {\n}\n",
  "lesson": "A Java source file can contain multiple top-level classes, but only one can be public. When a public class exists, the file name must match that class."
}
```

Break a rule (two public classes, or a mismatched file name) and you get a `400` with an explanation that names the exact field, for example `structures[1].className='class' is not a valid Java identifier`.

## Engineering highlights

- **Layered design.** The controller stays thin, validation is a dedicated `@Component`, and generation is a `@Service`, so each layer is unit-tested on its own.
- **Validation as data.** Allowed modifiers and reserved keywords are declarative sets, and identifiers are checked by regex. All problems are collected and reported together, not fail-on-first.
- **Secure file output.** File names are restricted to Java identifiers, and the resolved output path is checked to stay inside the output directory (path-traversal guard).
- **Testable I/O.** `CodeGenerationService` takes its output directory through a package-private constructor, so tests write to a temp folder.
- **PR-based workflow.** Every feature landed through a feature branch and pull request, with automated review fixes ([history](https://github.com/kshitija-begoho/begoho-self-teaching-engine/pulls?q=is%3Apr)).

## Project layout

```
src/main/java/com/begoho/selfteaching/engine/
├── controller/   FileStructureController      REST entry point
├── validator/    FileStructureValidator       Java language rules
├── service/      CodeGenerationService        builds and writes the .java file
└── dto/          FileStructureRequest, ClassStructure, GenerationResponse
src/main/resources/static/   lesson UI served by Spring Boot
frontend/                    React + Vite UI (gamified levels, in progress)
api-test.http                ready-to-run API requests
```

## Run it

Requirements: **Java 25** and Maven (the wrapper is included).

```bash
./mvnw spring-boot:run       # http://localhost:8080 serves the lesson UI
./mvnw test                  # unit tests
```

React frontend (optional):

```bash
cd frontend && npm install && npm run dev
```

## Tech stack

Java 25 · Spring Boot 3.5 (Web) · JUnit 5 · Maven · React 19 · Vite

## Roadmap

- [ ] Wire the React level UI to the API, and add XP and progress tracking
- [ ] Lesson 2: packages and imports
- [ ] Lesson 3: constructors, fields and encapsulation
- [ ] Compile the generated code in-process (`javax.tools.JavaCompiler`) to prove it builds
- [ ] Bean Validation (`@Valid`) and a global `@ControllerAdvice` error model
