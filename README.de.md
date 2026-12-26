# Kotlin von den Grundlagen bis zur Projektpraxis - Codelistings

[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | Deutsch | [Español](README.es.md)

## Über dieses Buch

Dieses Buch ist ein systematisches Kotlin-Lehrbuch auf Basis von Kotlin 2.4.x (K2-Compiler) und JDK 21. In vier Bänden und 35 Kapiteln beginnt es beim mentalen Modell der Sprache, behandelt Coroutinen und strukturierte Nebenläufigkeit, Flow, modulare Gradle-Projekte sowie Ktor-Serverentwicklung und mündet in zwei Praxisprojekte auf Unternehmensniveau. Es richtet sich an Einsteiger ohne Vorkenntnisse oder mit nur wenig Programmiererfahrung (etwa ein wenig Java) sowie an Backend-Entwickler, die von Java zu Kotlin wechseln möchten. Jede Technologieentscheidung nennt Einsatzszenarien und Begründung, und jedes Kapitel liefert ein umsetzbares Ergebnis.

## Merkmale dieses Buchs

- Basiert auf dem aktuellen stabilen Kotlin 2.4.x (K2-Compiler) und JDK 21; der gesamte Beispielcode ist aus den echten Fall-Repositories übertragen, lauffähig und frei von Versionsversatz.
- Entscheidungsrahmen statt Rezept: Für zentrale Entscheidungen wie null-sichere Aufrufarten, die Auswahl aus den fünf Scope-Funktionen und die Wahl unter den drei Flow-Typen liefert das Buch Entscheidungsrahmen und lehrt nicht nur, wie man schreibt, sondern auch, wann und warum man so schreibt.
- Zwei Wasserscheiden strukturieren den Schwerpunkt des Buchs, die Null-Sicherheit in Kapitel 4 und die Coroutinen/strukturierte Nebenläufigkeit in den Kapiteln 16-17, und führen Leser vom bloßen Beherrschen der Syntax zum ingenieurmäßigen Denken und Handeln.
- Zwei Einstiege für Einsteiger und Java-Umsteiger: Das Buch beginnt bei der Einrichtung der Umgebung und setzt keine Kotlin-Erfahrung voraus; Leser mit Java-Hintergrund können den eigenen Weg zur Java-Interoperabilität in Kapitel 19 und die Spring-Boot-4-Brücke in Kapitel 26 nehmen.

## Fall-Repositories

| Repository | Beschreibung |
| :--- | :--- |
| lab-management-system-kotlin | Laborverwaltungssystem (Ktor + Exposed + PostgreSQL), Kapitel 28-31 |
| saas-identity-platform-kotlin | SaaS-Identitätsplattform für mehrere Mandanten und Anwendungen (Ktor + JWT + Mandantentrennung), Kapitel 32-35 |

> Beide Fall-Repositories sind vollständige Projekte, die nach dem Klonen und dem Start gemäß der jeweiligen README sofort laufen. Sie enthalten vollständige Tests und Qualitätsgates (ktfmt / detekt / Kompilierung / Tests) und benötigen keine API-Keys von Drittanbietern.

## Zu den Codelistings

Alle Codelistings des Buchs sind in diesem Verzeichnis gesammelt und entsprechen den Überschriftenblöcken "代码清单 N-M" (Listing N-M) im Manuskript.

### Laufzeitumgebung

```bash
- JDK: 21
- IDE: IntelliJ IDEA (die Community Edition genügt)
- Build-Tool: Gradle 9.8.1 (Kotlin DSL)
- Sprache und zentrale Abhängigkeiten: Kotlin 2.4.21, Ktor 3.6.0 (gebündelt über ktor-bom), Exposed 1.5.1 (gebündelt über exposed-bom), kotlinx-coroutines 1.11.0, kotlinx-serialization 1.9.0, JUnit 6.1.3
- Datenbank: PostgreSQL (die Datenschicht verbindet sich über den R2DBC-Treiber)
```

### Verzeichnisstruktur

```
src/
├── 代码清单1-* … 代码清单34-*   # Kapitel 1-34, insgesamt 144 Listing-Dateien (benannt als 代码清单N-M_ 描述.扩展名)
└── extracted_code_manifest.json   # Index aller Listings (title/lang/chapter_file/line/extracted_file/source)
```
