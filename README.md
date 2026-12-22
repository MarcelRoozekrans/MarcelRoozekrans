<h1 align="center">Marcel Roozekrans</h1>

<p align="center">
  .NET engineer building <strong>ZeroAlloc.NET</strong>, compile-time .NET without reflection,<br>
  and <strong>AI libraries for .NET</strong>: agents, RAG, decisions and security. Based in the Netherlands.
</p>

<p align="center">
  <a href="https://roozekrans.nl"><img src="https://img.shields.io/badge/roozekrans.nl-0b1120?style=for-the-badge&logo=astro&logoColor=22d3ee" alt="Website"></a>
  <a href="https://zeroalloc.net"><img src="https://img.shields.io/badge/zeroalloc.net-0b1120?style=for-the-badge&logo=dotnet&logoColor=22d3ee" alt="ZeroAlloc.NET"></a>
  <a href="https://www.nuget.org/profiles/MarcelRoozekrans"><img src="https://img.shields.io/badge/NuGet-004880?style=for-the-badge&logo=nuget&logoColor=white" alt="NuGet"></a>
  <a href="https://www.linkedin.com/in/marcelroozekrans/"><img src="https://img.shields.io/badge/LinkedIn-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://dotnet.social/@MarcelRoozekrans"><img src="https://img.shields.io/badge/Mastodon-6364ff?style=for-the-badge&logo=mastodon&logoColor=white" alt="Mastodon"></a>
  <a href="https://bsky.app/profile/marcelroozekrans.bsky.social"><img src="https://img.shields.io/badge/Bluesky-0285ff?style=for-the-badge&logo=bluesky&logoColor=white" alt="Bluesky"></a>
  <a href="https://dev.to/marcelroozekrans"><img src="https://img.shields.io/badge/dev.to-0a0a0a?style=for-the-badge&logo=devdotto&logoColor=white" alt="dev.to"></a>
  <a href="https://github.com/sponsors/MarcelRoozekrans"><img src="https://img.shields.io/badge/Sponsor-ea4aaa?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="Sponsor"></a>
</p>

<p align="center">
  <strong>285+</strong> NuGet packages &nbsp;·&nbsp; <strong>7.1M+</strong> downloads
</p>

---

Two things get most of my time: moving .NET work from runtime to compile time, so it is fast, allocation-free and Native AOT safe, and giving AI agents in .NET the building blocks they are missing: a framework, retrieval, calibrated decisions, guardrails and real tools.

## ZeroAlloc.NET

A 100+ package ecosystem where every dispatch, registration, mapping and validation rule is wired at compile time by a Roslyn source generator — no reflection, no boxing, Native AOT safe throughout.

**[github.com/ZeroAlloc-Net](https://github.com/ZeroAlloc-Net)** · **[zeroalloc.net](https://zeroalloc.net)**

| Library | What it does | Package |
|---|---|:---:|
| [**Mediator**](https://github.com/ZeroAlloc-Net/ZeroAlloc.Mediator) | Dispatch resolved at compile time — no dictionaries, no virtual calls | [![ZeroAlloc.Mediator](https://img.shields.io/nuget/v/ZeroAlloc.Mediator?style=flat-square&logo=nuget&label=nuget&color=004880)](https://www.nuget.org/packages/ZeroAlloc.Mediator) |
| [**ORM**](https://github.com/ZeroAlloc-Net/ZeroAlloc.ORM) | Raw-SQL data access from `[Query]`/`[Command]` partial methods | [![ZeroAlloc.ORM](https://img.shields.io/nuget/v/ZeroAlloc.ORM?style=flat-square&logo=nuget&label=nuget&color=004880)](https://www.nuget.org/packages/ZeroAlloc.ORM) |
| [**Inject**](https://github.com/ZeroAlloc-Net/ZeroAlloc.Inject) | Compile-time DI with a standalone AOT container | [![ZeroAlloc.Inject](https://img.shields.io/nuget/v/ZeroAlloc.Inject?style=flat-square&logo=nuget&label=nuget&color=004880)](https://www.nuget.org/packages/ZeroAlloc.Inject) |
| [**Analyzers**](https://github.com/ZeroAlloc-Net/ZeroAlloc.Analyzers) | Flags allocations, boxing and virtual dispatch on hot paths | [![ZeroAlloc.Analyzers](https://img.shields.io/nuget/v/ZeroAlloc.Analyzers?style=flat-square&logo=nuget&label=nuget&color=004880)](https://www.nuget.org/packages/ZeroAlloc.Analyzers) |
| [**EventSourcing**](https://github.com/ZeroAlloc-Net/ZeroAlloc.EventSourcing) | Event streams, projections and aggregates, generated | [![ZeroAlloc.EventSourcing](https://img.shields.io/nuget/v/ZeroAlloc.EventSourcing?style=flat-square&logo=nuget&label=nuget&color=004880)](https://www.nuget.org/packages/ZeroAlloc.EventSourcing) |
| [**Templates**](https://github.com/ZeroAlloc-Net/ZeroAlloc.Templates) | `dotnet new` Clean Architecture API wiring 12 of the libraries together | [![ZeroAlloc.Templates](https://img.shields.io/nuget/v/ZeroAlloc.Templates?style=flat-square&logo=nuget&label=nuget&color=004880)](https://www.nuget.org/packages/ZeroAlloc.Templates) |

<sub>Plus Rest, Saga, Outbox, Pipeline, Scheduling, Serialisation, StateMachine, Resilience, Validation, ValueObjects, Results, Collections, Mapping, Telemetry, Specification, Authorization, AsyncEvents, Cache, Notify, Flux, TestHelpers and more.</sub>

## AI for .NET

A family of libraries for building AI agents in .NET on Microsoft.Extensions.AI, several of them built on ZeroAlloc.

| Project | What it does | Package |
|---|---|:---:|
| [**Thalos.NET**](https://github.com/MarcelRoozekrans/Thalos.NET) | ZeroAlloc-native agent framework on Microsoft Agent Framework, with AI.Sentinel security and MCP tool sources | [![Thalos.NET](https://img.shields.io/nuget/v/Thalos.NET?style=flat-square&logo=nuget&label=nuget&color=004880)](https://www.nuget.org/packages/Thalos.NET) |
| [**Rag.NET**](https://github.com/MarcelRoozekrans/Rag.NET) | Modular RAG pipeline — 74 packages covering chunking, vector stores, rerankers, data providers, evaluation | [![Rag.NET](https://img.shields.io/nuget/v/Rag.NET?style=flat-square&logo=nuget&label=nuget&color=004880)](https://www.nuget.org/packages/Rag.NET) |
| [**Minos.NET**](https://github.com/MarcelRoozekrans/Minos.NET) | Unofficial client for TypeSafe's Jev decision models — typed questions in, calibrated probabilities out; source-generated, Native AOT safe | [![Minos.NET.SystemOne](https://img.shields.io/nuget/v/Minos.NET.SystemOne?style=flat-square&logo=nuget&label=nuget&color=004880)](https://www.nuget.org/packages/Minos.NET.SystemOne) |
| [**AI.Sentinel**](https://github.com/MarcelRoozekrans/AI.Sentinel) | Security middleware for `IChatClient` — 56 detectors for the OWASP LLM Top 10 | [![AI.Sentinel](https://img.shields.io/nuget/v/AI.Sentinel?style=flat-square&logo=nuget&label=nuget&color=004880)](https://www.nuget.org/packages/AI.Sentinel) |
| [**Mnemosyne.NET**](https://github.com/MarcelRoozekrans/Mnemosyne.NET) | Procedural memory for agents — store, find and reuse proven problem-solving procedures on PostgreSQL and pgvector | [![Mnemosyne.NET](https://img.shields.io/nuget/v/Mnemosyne.NET?style=flat-square&logo=nuget&label=nuget&color=004880)](https://www.nuget.org/packages/Mnemosyne.NET) |
| [**Ariadne.NET**](https://github.com/MarcelRoozekrans/Ariadne.NET) | Architecture rule packs — declare layers and dependency rules in YAML, then generate and check code against them | [![Ariadne.NET](https://img.shields.io/nuget/v/Ariadne.NET?style=flat-square&logo=nuget&label=nuget&color=004880)](https://www.nuget.org/packages/Ariadne.NET) |
| [**Daedalus.NET**](https://github.com/MarcelRoozekrans/Daedalus.NET) | Reference application for Thalos.NET — AI task execution with Railway-Oriented Programming, Blazor and console front ends, orchestrated by Aspire | — |

### Tools for coding agents

MCP servers that give agents real understanding instead of a text search.

| Project | What it does | Package |
|---|---|:---:|
| [**roslyn-codelens-mcp**](https://github.com/MarcelRoozekrans/roslyn-codelens-mcp) | 67 tools exposing Roslyn semantic analysis — call graphs, DI graphs, diagnostics, code fixes, refactoring, test intelligence | [![RoslynCodeLens.Mcp](https://img.shields.io/nuget/v/RoslynCodeLens.Mcp?style=flat-square&logo=nuget&label=nuget&color=004880)](https://www.nuget.org/packages/RoslynCodeLens.Mcp) |
| [**memorylens-mcp**](https://github.com/MarcelRoozekrans/memorylens-mcp) | .NET memory profiling — in-process heap snapshots, leak heuristics, actionable fix suggestions | [![MemoryLens.Mcp](https://img.shields.io/nuget/v/MemoryLens.Mcp?style=flat-square&logo=nuget&label=nuget&color=004880)](https://www.nuget.org/packages/MemoryLens.Mcp) |
| [**LongtermMemory-MCP**](https://github.com/MarcelRoozekrans/LongtermMemory-MCP) | Persistent semantic memory, fully local — SQLite + a local transformer, no API keys | [![longterm-memory-mcp](https://img.shields.io/npm/v/longterm-memory-mcp?style=flat-square&logo=npm&label=npm&color=cb3837)](https://www.npmjs.com/package/longterm-memory-mcp) |

<sub>More libraries, analyzers and tools: <a href="https://roozekrans.nl/projects">roozekrans.nl/projects</a>.</sub>

## GitHub activity

<p align="center">
  <a href="https://gitshine.com/stats/MarcelRoozekrans"><img alt="MarcelRoozekrans' GitHub stats" src="https://gitshine.com/card/MarcelRoozekrans"></a>
</p>

## Sponsor

If my open source work saves you time, consider sponsoring to help me keep maintaining and building more.

**What sponsorship funds:**

- Continued maintenance of the ZeroAlloc.NET packages
- New features and .NET version upgrades across all projects
- More MCP servers and AI tooling for .NET developers
- Time I can spend on OSS instead of client work

<p align="center">
  <a href="https://github.com/sponsors/MarcelRoozekrans"><img src="https://img.shields.io/badge/%E2%9D%A4%20Become%20a%20sponsor-ea4aaa?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="Become a sponsor"></a>
</p>
