# Kotlin de los fundamentos a la práctica con proyectos - Listados de código

[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Deutsch](README.de.md) | Español

## Sobre este libro

Este libro es un tutorial sistemático de Kotlin basado en Kotlin 2.4.x (compilador K2) + JDK 21. A lo largo de cuatro volúmenes y 35 capítulos, parte del modelo mental del lenguaje, cubre corrutinas y concurrencia estructurada, Flow, la ingeniería multimódulo con Gradle y el desarrollo de servidores con Ktor, y culmina en dos proyectos prácticos de nivel empresarial. Está dirigido a principiantes sin base o con poca experiencia en programación (por ejemplo, algo de Java), así como a desarrolladores backend que quieren migrar de Java a Kotlin. Cada elección tecnológica incluye sus escenarios de aplicación y su justificación, y cada capítulo entrega un resultado accionable.

## Características del libro

- Basado en la versión estable actual de Kotlin 2.4.x (compilador K2) y JDK 21; todo el código de ejemplo se transcribe de los repositorios de ejemplo reales, es ejecutable y no presenta desajustes de versión.
- Guiado por marcos de decisión: las decisiones clave (estilos de llamada seguros frente a nulos, elegir una de las cinco funciones de alcance y escoger entre los tres tipos de Flow) se acompañan de marcos de decisión que enseñan no solo cómo escribir, sino también cuándo hacerlo y por qué de esa forma.
- Organiza el núcleo del libro en torno a dos hitos (la seguridad frente a nulos del capítulo 4 y las corrutinas y la concurrencia estructurada de los capítulos 16-17) para llevar al lector de «saber escribir sintaxis» a «pensar y trabajar como ingeniero».
- Doble entrada para quienes parten de cero y para quienes migran desde Java: comienza con la configuración del entorno y no asume que el lector haya escrito Kotlin; quienes tienen formación en Java pueden seguir el camino específico de interoperabilidad con Java del capítulo 19 y el puente con Spring Boot 4 del capítulo 26.

## Repositorios de ejemplo

| Repositorio | Descripción |
| :--- | :--- |
| lab-management-system-kotlin | Sistema de gestión de laboratorio (Ktor + Exposed + PostgreSQL), capítulos 28-31 |
| saas-identity-platform-kotlin | Plataforma de identidad SaaS multiinquilino y multiaplicación (Ktor + JWT + aislamiento por inquilino), capítulos 32-35 |

> Ambos repositorios de ejemplo son proyectos completos que funcionan nada más clonarlos y seguir su propio README. Incluyen pruebas completas y controles de calidad (ktfmt / detekt / compilación / pruebas) y no dependen de claves API de terceros.

## Sobre los listados de código

Todos los listados de código del libro están recogidos en este directorio y corresponden a los bloques de título "代码清单 N-M" (Listado N-M) del manuscrito.

### Entorno de ejecución

```bash
- JDK: 21
- IDE: IntelliJ IDEA (basta la Community Edition)
- Herramienta de compilación: Gradle 9.8.1 (Kotlin DSL)
- Lenguaje y dependencias principales: Kotlin 2.4.21, Ktor 3.6.0 (unificado mediante ktor-bom), Exposed 1.5.1 (unificado mediante exposed-bom), kotlinx-coroutines 1.11.0, kotlinx-serialization 1.9.0, JUnit 6.1.3
- Base de datos: PostgreSQL (la capa de acceso a datos se conecta mediante el driver R2DBC)
```

### Estructura de directorios

```
src/
├── 代码清单1-* … 代码清单34-*   # Capítulos 1-34, 144 archivos de listado en total (nombrados 代码清单N-M_ 描述.扩展名)
└── extracted_code_manifest.json   # Índice de todos los listados (title/lang/chapter_file/line/extracted_file/source)
```
