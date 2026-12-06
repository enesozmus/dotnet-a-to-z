# .NET A to Z

My structured journey to becoming a job-ready **.NET backend developer**: from what .NET actually is, through C# and runtime internals, to ASP.NET Core, databases, security, distributed systems and deployment.

The heart of this repository is a series of **lesson notes**: one short, blog-style article per lesson, written in Turkish, published in order as I learn. Practical lessons also include sample code and exercises next to the notes.

## Progress

Full lesson list with subtopics: [ROADMAP.md](ROADMAP.md)

| # | Module | Lessons | Done |
|---|--------|:-------:|:----:|
| 00 | .NET Platform & Tooling | 19 | 0 |
| 01 | C# Fundamentals | 9 | 0 |
| 02 | OOP & the Type System | 11 | 0 |
| 03 | Advanced C# | 12 | 0 |
| 04 | Runtime & Memory | 7 | 0 |
| 05 | Concurrency & Async | 11 | 0 |
| 06 | Testing | 7 | 0 |
| 07 | Design & Principles | 11 | 0 |
| 08 | Databases & SQL | 8 | 0 |
| 09 | Entity Framework Core | 10 | 0 |
| 10 | Web Fundamentals | 6 | 0 |
| 11 | ASP.NET Core | 18 | 0 |
| 12 | Security | 8 | 0 |
| 13 | Caching, Messaging & Distributed Systems | 8 | 0 |
| 14 | Architecture | 7 | 0 |
| 15 | DevOps, Cloud & Observability | 9 | 0 |
| 16 | CS Fundamentals & Interview Prep | 4 | 0 |
| 17 | Capstone Project | 4 | 0 |
| | **Total** | **169** | **0** |

## Repository layout

```
├── ROADMAP.md                # All lessons and their subtopics
├── docs/ai/                  # Mentor prompt and session handoff notes
├── modules/
│   └── <NN-module>/
│       ├── README.md         # Module index
│       └── <NN-lesson>/
│           ├── README.md     # The lesson note (blog-style article)
│           └── src/          # Sample code and exercises (practical lessons)
└── projects/                 # Mini projects and the capstone
```

## How I study

Each lesson is broken into small steps and learned one step at a time, with a question after every step. Practical lessons add sample code and an exercise I write myself. The lesson ends with reinforcement questions and a lesson note, which is committed together with the progress update. Earlier lessons come back through spaced repetition, module-end mock interviews and mini projects.

## Tech

.NET 10 (LTS) · C# 14 · xUnit · ASP.NET Core · EF Core · Docker · GitHub Actions

## Conventions

- Commits follow [Conventional Commits](https://www.conventionalcommits.org/) with the lesson number as scope, e.g. `docs(00.03): add lesson notes on what .NET is`.
- Nullable reference types are enabled and warnings are treated as errors across the solution.

## About AI usage

I use an AI assistant as a **mentor**: it teaches each lesson step by step, asks me questions, reviews my code and drafts the lesson notes, which I then edit. Exercise code is written by me. The mentor's instructions and my session handoff notes are public in [`docs/ai/`](docs/ai/).
