# CLAUDE.md

Guidance for AI assistants working in this repository.

## Project Overview

Educational reference implementation of all 23 Gang of Four design patterns in
modern C# 14 on .NET 10. The repo is a single console application that
demonstrates each pattern via an interactive-style sequence of `Console.WriteLine`
demos driven from `Program.cs`.

This is a learning resource first and production code second. Clarity, faithful
adherence to the canonical GoF structure, and readable real-world analogies
matter more than micro-optimizations or clever abstractions.

## Repository Layout

```
LearnDesignPatterns/
├── DesignPatternsPractice.sln              # Solution (single project)
├── DesignPatternsPractice.App/
│   ├── DesignPatternsPractice.App.csproj   # net10.0, Nullable+ImplicitUsings enabled
│   ├── Program.cs                          # Top-level statements; runs every demo
│   ├── README.md                           # App-level pattern catalog
│   └── DesignPatterns/
│       ├── Creational/   (5 patterns)
│       │   ├── Singleton/        Singleton.cs        + Singleton.md
│       │   ├── FactoryMethod/    *Example.cs         + *.md
│       │   ├── AbstractFactory/  ...
│       │   ├── Builder/          ...
│       │   └── Prototype/        ...
│       ├── Structural/   (7 patterns: Adapter, Bridge, Composite,
│       │                             Decorator, Facade, Flyweight, Proxy)
│       └── Behavioral/   (11 patterns: ChainOfResponsibility, Command,
│                                       Interpreter, Iterator, Mediator,
│                                       Memento, Observer, State, Strategy,
│                                       TemplateMethod, Visitor)
├── .github/
│   ├── workflows/ci.yml                    # Build, test, format, CodeQL, md lint
│   ├── ISSUE_TEMPLATE/                     # bug_report.yml, feature_request.yml
│   └── pull_request_template.md
├── README.md        # Top-level marketing/learning README
├── CONTRIBUTING.md  # Pattern authoring template + coding standards
├── CHANGELOG.md     # Keep-a-Changelog format, SemVer
├── SECURITY.md
└── LICENSE          # MIT
```

There is currently **no test project**. Adding one (xUnit/NUnit) is listed as
future work in `CHANGELOG.md`; if you add tests, create a sibling
`DesignPatternsPractice.Tests` project and register it in the `.sln`.

## Build & Run

```bash
dotnet restore
dotnet build --configuration Release
dotnet run --project DesignPatternsPractice.App
dotnet format                                 # auto-fix style
dotnet format --verify-no-changes             # what CI enforces
```

Running the app executes every pattern demo top-to-bottom. There is no menu or
argument parsing — `Program.cs` is a flat sequence of sections separated by
`Console.WriteLine("\n--- <Pattern> Pattern Demo ---");` headers.

## CI Expectations (`.github/workflows/ci.yml`)

Triggers: push to `main`/`develop`, PRs to `main`.

Three jobs must pass:
1. **test** — `dotnet restore` → `dotnet build --no-restore -c Release` →
   `dotnet test --no-build -c Release` → `dotnet format --verify-no-changes`.
2. **code-quality** — CodeQL analysis for C#.
3. **documentation** — markdown link check and markdown lint over
   `README.md`, `CONTRIBUTING.md`, `CHANGELOG.md`.

Before pushing, always run `dotnet build` and `dotnet format --verify-no-changes`
locally. Broken markdown links in the three checked files will fail CI.

## Conventions

### Namespaces and files
- Namespace matches folder path: `DesignPatterns.<Category>.<PatternName>`
  (e.g. `DesignPatterns.Behavioral.Observer`).
- Namespaces use the **block-scoped** form (`namespace X { ... }`), not
  file-scoped — match the surrounding style.
- One `.cs` file per pattern containing all related types
  (interfaces, concrete classes, real-world example classes).
  - `Singleton/Singleton.cs` is the lone exception to the naming rule.
  - Everything else uses `<Pattern>Example.cs` (e.g. `BuilderExample.cs`,
    `ObserverExample.cs`).
- Each pattern folder ships a companion `<Pattern>.md` explaining intent,
  analogy, use cases, benefits/drawbacks — follow the template in
  `CONTRIBUTING.md` when adding or updating one.

### Code style
- `Nullable` and `ImplicitUsings` are both `enable` in the `.csproj` — rely on
  the implicit `System.*` usings; don't re-add them.
- Target C# 14 features where they add clarity: records, pattern matching,
  expression-bodied members, collection expressions, primary constructors.
- Follow [Microsoft C# coding conventions](https://learn.microsoft.com/dotnet/csharp/fundamentals/coding-style/coding-conventions).
  `dotnet format` is the source of truth for whitespace.
- Private fields use `_camelCase`. Public members use `PascalCase`.
- XML doc comments are welcome on public types and methods but are not
  required on demo-only helpers.

### Adding a new pattern example
1. Create `DesignPatterns/<Category>/<PatternName>/<PatternName>Example.cs`
   with the canonical GoF roles plus one concrete real-world scenario.
2. Add `<PatternName>.md` using the template in `CONTRIBUTING.md`
   (Overview → Problem → Analogy → Implementation → Examples → Benefits →
   Drawbacks → When to Use → Best Practices → Testing → Summary).
3. Add a `using DesignPatterns.<Category>.<PatternName>;` line at the top of
   `Program.cs` and a new `--- <Pattern> Pattern Demo ---` section that
   exercises the example.
4. Update the pattern tables in the root `README.md` and
   `DesignPatternsPractice.App/README.md` if you are adding a **new** pattern
   rather than extending an existing one.
5. Add an entry to `CHANGELOG.md` under `[Unreleased]`.

### Working inside `Program.cs`
`Program.cs` uses top-level statements and cannot contain new type
declarations above the statements. When a demo needs a disambiguator (because
two patterns share a type name like `Document`, `Director`, `RemoteControl`,
etc.), use a fully-qualified type name inline — e.g.
`new DesignPatterns.Creational.Builder.Director()` — rather than adding
aliases. Existing code follows this pattern; preserve it.

### Real-world examples
Each pattern includes at least one domain-flavored scenario alongside the
textbook shapes — payment processing, coffee shop add-ons, stock tickers,
home theater facade, etc. When extending a pattern, prefer adding a new
scenario to its existing `*Example.cs` file instead of creating parallel
files.

## Git Workflow

- Default working branch for Claude-authored documentation changes in this
  environment: `claude/add-claude-documentation-cQ3OK`.
- Create focused, atomic commits with descriptive messages
  (see recent `git log` for tone: *"Fix whitespace formatting issues identified
  by GitHub Actions CI"*).
- **Never** force-push to `main`. Never commit `.env`, credentials, or binaries.
- Do **not** open pull requests unless the user explicitly asks.

## What Not to Do

- Don't invent a fourth pattern category or reshape the `Creational /
  Structural / Behavioral` folder split — it matches the GoF taxonomy
  referenced in every README.
- Don't split a pattern's types across multiple files "for cleanliness" —
  keeping each pattern in one `*Example.cs` file is a deliberate teaching
  choice so readers can see the full structure in one screen.
- Don't rename folders/files without also updating the many `[Pattern](path/)`
  links in `README.md` and `DesignPatternsPractice.App/README.md`. The
  `documentation` CI job will catch broken links.
- Don't introduce third-party NuGet dependencies for demo purposes — the
  project is intentionally dependency-free so readers can focus on language
  and pattern mechanics.
- Don't add async/DI/framework infrastructure to a pattern unless it is
  directly illustrating the pattern. The examples stay small on purpose.
