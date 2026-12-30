# Kotlin from Basics to Project Practice - Code Listings

## 📖 Buy the Book · 购买本书

This repository is the companion code for the book. All editions & purchase links: **[https://author.xiangru.uk/books/kotlin](https://author.xiangru.uk/books/kotlin)**

- Kindle（繁體中文）: https://www.amazon.com/dp/B0HQ16BN7L

English | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Deutsch](README.de.md) | [Español](README.es.md)

## About This Book

This book is a systematic Kotlin tutorial built on Kotlin 2.4.x (the K2 compiler) + JDK 21. Its four volumes and 35 chapters start from the language's mental model, cover coroutines and structured concurrency, Flow, multi-module Gradle engineering, and Ktor server-side development, and culminate in two enterprise-grade project case studies. It is written for beginners with no background or only a little programming experience (such as a bit of Java), as well as backend developers who want to migrate from Java to Kotlin. Every technology choice comes with its applicable scenarios and rationale, and every chapter delivers one actionable result.

## What Makes This Book Different

- Built on the current stable Kotlin 2.4.x (K2 compiler) and JDK 21; all sample code is transcribed from the real case repositories, is runnable, and has no version drift.
- Decision-framework driven: for key choices such as null-safe call styles, picking one of the five scope functions, and choosing among the three Flow types, the book provides decision frameworks, teaching not only how to write code but also when to write it and why that way.
- Organized around two watersheds, null safety in Chapter 4 and coroutines/structured concurrency in Chapters 16-17, to help readers move from "knowing the syntax" to "thinking like an engineer."
- Two entry points for zero-background learners and Java migrants: the book starts from environment setup and assumes no prior Kotlin; readers with a Java background can take the dedicated Java interop path in Chapter 19 and the Spring Boot 4 bridge in Chapter 26.

## Case Repositories

| Repository | Description |
| :--- | :--- |
| lab-management-system-kotlin | Laboratory management system (Ktor + Exposed + PostgreSQL), Chapters 28-31 |
| saas-identity-platform-kotlin | SaaS multi-tenant, multi-app identity platform (Ktor + JWT + tenant isolation), Chapters 32-35 |

> Both case repositories are complete projects that run out of the box after cloning and following their own READMEs. They include full tests and quality gates (ktfmt / detekt / compilation / tests) and require no third-party API keys.

## About the Code Listings

All code listings in this book are collected in this directory, corresponding to the "代码清单 N-M" (Listing N-M) caption blocks in the manuscript.

### Environment

```bash
- JDK: 21
- IDE: IntelliJ IDEA (Community Edition is sufficient)
- Build tool: Gradle 9.8.1 (Kotlin DSL)
- Language and core dependencies: Kotlin 2.4.21, Ktor 3.6.0 (unified via ktor-bom), Exposed 1.5.1 (unified via exposed-bom), kotlinx-coroutines 1.11.0, kotlinx-serialization 1.9.0, JUnit 6.1.3
- Database: PostgreSQL (the data access layer connects via the R2DBC driver)
```

### Directory Structure

```
src/
├── 代码清单1-* … 代码清单34-*   # Chapters 1-34, 144 listing files in total (named 代码清单N-M_ 描述.扩展名)
└── extracted_code_manifest.json   # Index of all listings (title/lang/chapter_file/line/extracted_file/source)
```
