# Hello Python

Ejercicios del curso [Hello Python de MoureDev](https://github.com/mouredev/Hello-Python), de fundamentos de Python desde cero.

[![Python](https://img.shields.io/badge/Python-3.10+-yellow?style=for-the-badge&logo=python&logoColor=white&labelColor=101010)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.88.0+-00a393?style=for-the-badge&logo=fastapi&logoColor=white&labelColor=101010)](https://fastapi.tiangolo.com)
[![MongoDB](https://img.shields.io/badge/MongoDB-6.0+-00684A?style=for-the-badge&logo=mongodb&logoColor=white&labelColor=101010)](https://www.mongodb.com)
[![ChatGPT](https://img.shields.io/badge/ChatGPT-GPT--4-7CF178?style=for-the-badge&logo=openai&logoColor=white&labelColor=101010)](https://platform.openai.com)

### Fundamentos desde cero - Basico

> Código: Directorio "Basic" en el proyecto

* Lección 1 - Configuración
* Lección 2 - Hola Mundo
* Lección 3 - Variables
* Lección 4 - Operadores
* Lección 5 - Strings
* Lección 6 - Listas
* Lección 7 - Tuplas
* Lección 8 - Sets
* Lección 9 - Diccionarios
* Lección 10 - Condicionales
* Lección 11 - Bucles/Loops/Ciclos
* Lección 12 - Funciones
* Lección 13 - Clases
* Lección 14 - Excepciones
* Lección 15 - Módulos
### Fundamentos desde cero - Intermedio

> Código: Directorio "Intermediate" en el proyecto

* Lección 1 - Dates
* Lección 2 - List Comprehension
* Lección 3 - Resolución de retos de programación
* Lección 4 - Lambdas
* Lección 5 - Funciones de orden superior
* Lección 6 - Tipos de error
* Lección 7 - Manejo de ficheros
* Lección 8 - Expresiones regulares
* Lección 9 - Manejo de paquetes

### Backend desde cero

El código del backend con FastAPI y MongoDB está en el repositorio [PythonFastApi](https://github.com/facundogirardi/PythonFastApi).

## Objetivo

- Registro de aprendizaje de **Python desde cero**: cada lección del curso es un ejercicio corto y ejecutable.
- Sirve como material de consulta rápida de la sintaxis y la librería estándar.

## Cómo ejecutar los ejercicios

Requiere Python 3.10 o superior. Las lecciones básicas solo usan la biblioteca estándar. La lección intermedia 9 (manejo de paquetes) usa numpy, pandas y requests:

```bash
python -m venv .venv
.venv\Scripts\activate          # Linux / macOS: source .venv/bin/activate
pip install -r requirements.txt
```

Cada lección se ejecuta desde su carpeta, por ejemplo:

```bash
cd Intermediate
python 08_python_package_manager.py
```

## Flujo de trabajo con Git

- `main` es la rama estable: siempre compila y pasa los tests.
- Cada cambio se hace en una rama corta que sale de `main`, con un prefijo según el tipo: `feat/`, `fix/`, `docs/` o `chore/`.
- Los commits son chicos y describen qué cambia y por qué (por ejemplo, `fix: redondeo de importes negativos`).
- Se abre un Pull Request contra `main` y se mergea después de revisarlo. Este repo no tiene CI: son scripts sueltos de práctica.

```bash
git switch main && git pull
git switch -c feat/mi-cambio
# cambios + tests; antes de subir, lo mismo que corre el CI:
python Basic/00_helloworld.py   # cualquier ejercicio se corre así
git add -A && git commit -m "feat: descripción del cambio"
git push -u origin feat/mi-cambio
gh pr create --fill
```

<!-- portfolio:start -->

---

### Más proyectos

Este repo forma parte de mi portfolio de **Go, Cloud (GCP), Python e IA aplicada a la modernización mainframe**.

| Proyecto | Qué hace | Stack |
|---|---|---|
| [legacy2go-ai](https://github.com/facundogirardi/legacy2go-ai) | Traduce Natural, COBOL y JCL a Go idiomático usando Claude | Go · IA |
| [mainframe-mcp](https://github.com/facundogirardi/mainframe-mcp) | Servidor MCP para que agentes de IA analicen JCL de z/OS | Python · MCP |
| [recordlayout-web](https://github.com/facundogirardi/recordlayout-web) | Diseños de registro COBOL/Natural en la web ([demo](https://recordlayout-web-copognmqpa-uc.a.run.app/#ejemplo=MOVIM.cbl)) | Go · TypeScript · Cloud Run |
| [recordlayout](https://github.com/facundogirardi/recordlayout) | CLI de diseños de registro a JSON/CSV con totales | Go |
| [gcp-mainframe-ingest](https://github.com/facundogirardi/gcp-mainframe-ingest) | Pipeline serverless GCS → Eventarc → Cloud Run → BigQuery con Terraform | Go · GCP |
| [go-scraper](https://github.com/facundogirardi/go-scraper) | Crawler concurrente con CLI y versión web en tiempo real ([demo](https://go-scraper-web-copognmqpa-uc.a.run.app)) | Go · TypeScript · Cloud Run |
| [mfconv](https://github.com/facundogirardi/mfconv) | Conversor de archivos mainframe (EBCDIC, COMP-3) a CSV/JSONL | Rust |
| [go-para-natural](https://github.com/facundogirardi/go-para-natural) | Curso de Go para programadores Natural/ADABAS | Go |

[Perfil de GitHub](https://github.com/facundogirardi) · [CV](https://storage.googleapis.com/cv-facundo-2026/CV-Facundo-Girardi.pdf) · [LinkedIn](https://www.linkedin.com/in/facundo-girardi/)
<!-- portfolio:end -->
