# .NET A to Z

My structured journey to becoming a job-ready **.NET backend developer**: from C# fundamentals and runtime internals to ASP.NET Core, databases, security, distributed systems and deployment.

Every topic is studied one at a time and lives in its own folder with code, tests where it makes sense, and a short write-up in my own words.

## Progress

Full topic list: [ROADMAP.md](ROADMAP.md)

| # | Module | Topics | Done |
|---|--------|:------:|:----:|
| 00 | Tooling & Platform | 8 | 0 |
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
| | **Total** | **158** | **0** |

## Repository layout

```
├── ROADMAP.md                # All topics with progress
├── docs/ai/                  # Mentor prompt and session handoff notes
├── modules/
│   └── <NN-module>/
│       ├── README.md         # Module summary and interview questions
│       └── <NN-topic>/       # Code, tests and my notes for one topic
└── projects/                 # Mini projects and the capstone
```

## How I study

Each topic follows the same loop: **explanation → exercise → code review → reinforcement questions → notes in my own words → commit**. Earlier topics come back through spaced repetition, module-end mock interviews and mini projects that combine them.

Topic notes are written in Turkish, my native language; code, commits and this README are in English.

## Tech

.NET 10 (LTS) · C# 14 · xUnit · ASP.NET Core · EF Core · Docker · GitHub Actions

## Conventions

- Commits follow [Conventional Commits](https://www.conventionalcommits.org/) with the module number as scope, e.g. `feat(03): implement custom Where with yield`.
- Nullable reference types are enabled and warnings are treated as errors across the solution.

## About AI usage

I use an AI assistant as a **mentor**: it explains topics, reviews my code and asks me questions. The code in this repository is written by me. The mentor's instructions and my session handoff notes are public in [`docs/ai/`](docs/ai/).
