# Kotlin 從入門到專案實踐 - 程式碼清單

[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | 繁體中文 | [Deutsch](README.de.md) | [Español](README.es.md)

## 關於本書

本書是一本基於 Kotlin 2.4.x（K2 編譯器）+ JDK 21 的系統性 Kotlin 教程，全書四卷 35 章，從語言心智模型講起，覆蓋協程與結構化併發、Flow、Gradle 多模組工程化與 Ktor 服務端開發，最終落到兩個企業級專案實戰。面向零基礎或僅有少量程式設計經驗（如一點 Java 基礎）的初學者，以及想從 Java 遷移到 Kotlin 的後端開發者。每個技術選型都附帶適用場景與選擇理由，每章交付一個可操作的成果。

## 本書特點

- 基於當前穩定版 Kotlin 2.4.x（K2 編譯器）與 JDK 21，示例程式碼全部從真實案例倉轉寫、可執行，無版本錯位。
- 決策框架驅動：空安全呼叫方式、作用域函式五選一、Flow 三種流選型等關鍵選型均給出決策框架，不只教怎麼寫，還教什麼時候寫、為什麼這樣寫。
- 以第 4 章空安全與第 16-17 章協程/結構化併發兩道分水嶺組織全書重點，幫助讀者從「會寫語法」進入「工程思維做事」。
- 零基礎與 Java 遷移雙入口：從環境搭建講起，不假設讀者寫過 Kotlin；有 Java 背景的讀者可走第 19 章 Java 互操作專路與第 26 章 Spring Boot 4 橋接。

## 案例倉庫

| 倉庫名                            | 說明                                                             |
| :-------------------------------- | :--------------------------------------------------------------- |
| lab-management-system-kotlin      | 實驗室管理系統（Ktor + Exposed + PostgreSQL），對應第 28~31 章     |
| saas-identity-platform-kotlin     | SaaS 多租戶多應用身份平臺（Ktor + JWT + 租戶隔離），對應第 32~35 章      |

> 兩個案例倉均為 clone 後按各自 README 啟動即可跑通的完整工程，包含完整測試與質量門控（ktfmt / detekt / 編譯 / 測試），無第三方 API Key 依賴。

## 程式碼清單說明

本書所有程式碼清單均收錄於本目錄，對應書稿中「程式碼清單 N-M」標題塊。

### 執行環境

```bash
- JDK：21
- IDE：IntelliJ IDEA（社区版即可）
- 构建工具：Gradle 9.8.1（Kotlin DSL）
- 语言与核心依赖：Kotlin 2.4.21、Ktor 3.6.0（ktor-bom 收口）、Exposed 1.5.1（exposed-bom 收口）、kotlinx-coroutines 1.11.0、kotlinx-serialization 1.9.0、JUnit 6.1.3
- 数据库：PostgreSQL（数据访问层经 R2DBC 驱动连接）
```

### 目錄結構

```
src/
├── 代码清单1-* … 代码清单34-*   # 第 1-34 章，共 144 个清单文件（命名「代码清单N-M_ 描述.扩展名」）
└── extracted_code_manifest.json   # 全部清单索引（title/lang/chapter_file/line/extracted_file/source）
```
