
# Bola Marcada — API

A REST API built with FastAPI to support the Bola Marcada application.

## Overview

This repository contains the backend implementation of Bola Marcada.

The application provides an API layer for managing application resources, validating incoming data, and interacting with a relational database.

The backend uses FastAPI for request handling, Pydantic for data validation, and SQLAlchemy for database interaction.

## Related Repository

- [Bola Marcada — Frontend](https://github.com/thmsVDC/bola-marcada-frontend)

## Tech Stack

| Component | Technology |
| --- | --- |
| Language | Python 3.10+ |
| Backend framework | FastAPI |
| ASGI server | Uvicorn |
| Data validation | Pydantic |
| ORM | SQLAlchemy |
| API documentation | Swagger UI, ReDoc |

## Architecture

The backend separates API request handling, data validation, and database models.

```mermaid
flowchart TD
    A[Frontend] <-->|HTTP / JSON| B[FastAPI]
    B <--> C[Pydantic Schemas]
    B <--> D[SQLAlchemy Models]
    D <--> E[(Database)]
```

## Getting Started

### Prerequisites

- Python 3.10 or later
- Git
- pip

### Installation

Clone the repository:

```bash
git clone https://github.com/thmsVDC/bola-marcada-api.git
cd bola-marcada-api
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate the environment on Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

Or on Linux and macOS:

```bash
source .venv/bin/activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

### Run the Application

Start the development server:

```bash
uvicorn main:app --reload
```

The API will be available at:

http://127.0.0.1:8000

## API Documentation

FastAPI automatically generates interactive API documentation based on the implemented endpoints and data schemas.

| Interface | URL |
| --- | --- |
| Swagger UI | http://127.0.0.1:8000/docs |
| ReDoc | http://127.0.0.1:8000/redoc |
| OpenAPI specification | http://127.0.0.1:8000/openapi.json |

Swagger UI allows developers to explore and test API endpoints directly from the browser.

## Project Structure

```text
bola-marcada-api/
├── main.py
├── models.py
├── schemas.py
├── requirements.txt
└── README.md
```

| File | Responsibility |
| --- | --- |
| `main.py` | FastAPI application entry point |
| `models.py` | SQLAlchemy database models |
| `schemas.py` | Pydantic validation and data contracts |
| `requirements.txt` | Python dependencies |

## Academic Context

Bola Marcada was developed as an academic project at the National Institute of Telecommunications (Inatel).

The backend explores practical software engineering concepts, including:

- REST API development.
- Backend architecture.
- Data validation.
- Object-relational mapping.
- Frontend and backend integration.
- Automatic API documentation.

## References

- [Python](https://www.python.org/)
- [FastAPI](https://fastapi.tiangolo.com/)
- [Uvicorn](https://www.uvicorn.org/)
- [Pydantic](https://docs.pydantic.dev/)
- [SQLAlchemy](https://www.sqlalchemy.org/)
