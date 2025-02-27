## Introducción

En Line Counters, el aseguramiento de la calidad del software (SQA) es una de nuestras principales prioridades. Sabemos que seguir las mejores prácticas de ingeniería no solo mejora la calidad del producto final, sino que también optimiza la eficiencia del equipo y garantiza la satisfacción del usuario. Adoptar estándares rigurosos, realizar pruebas continuas y mantener un ciclo de retroalimentación constante son fundamentales para asegurar que nuestros proyectos sean sólidos, escalables y libres de errores. 

Para nosotros, la calidad no es un objetivo final, sino un proceso continuo que impulsa la mejora constante de nuestras herramientas y metodologías.

## SQA en nuestro flujo de desarrollo

### Estructura de ramas

El modelo de administración de ramas adoptado por el equipo se encuentra basado en [Git Flow](https://www.atlassian.com/es/git/tutorials/comparing-workflows/gitflow-workflow) el cual permite una integración controlada y progresiva de los cambios en el código:

1. **feature** – Cada nueva funcionalidad o corrección se desarrolla en una rama independiente derivada de development.
2. **development** – Rama principal para la integración de nuevas funcionalidades antes de ser evaluadas en el entorno de QA.
3. **qa** – Espacio de validación donde se realizan pruebas antes de la liberación a producción.
4. **main** – Rama estable que contiene el código aprobado para su implementación en producción.

Cada modificación en el código debe ser incorporada mediante un Pull Request (PR), el cual es revisado por al menos un miembro del equipo antes de su fusión.

### Nombrado de confirmaciones

Para estandarizar los mensajes de confirmación en el repositorio hemos decidido utilizar [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/). De esta manera, se asegura que cada mensaje siga una estructura consistente, facilitando la comprensión del historial de cambios y la automatización de tareas, como la generación de versiones y changelogs.

### Git Hooks

Hemos decidido incorporar el uso de hooks de pre-commit que verifican el código antes de realizar una confirmación en el repositorio. De esta manera, se asegura que la confirmación esté libre de errores de sintaxis o formato, y que los mensajes de confirmación sigan el formato establecido por el equipo.

```yaml
repos:
- repo: https://github.com/astral-sh/ruff-pre-commit
  rev: v0.9.6
  hooks:
    - id: ruff
    - id: ruff-format

-   repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v5.0.0
    hooks:
    -   id: check-ast
    -   id: check-docstring-first
    -   id: end-of-file-fixer
    -   id: no-commit-to-branch
        args: [--branch, development, --branch, qa, --branch, main]
    -   id: requirements-txt-fixer
    -   id: trailing-whitespace

-   repo: https://github.com/compilerla/conventional-pre-commit
    rev: v4.0.0
    hooks:
      - id: conventional-pre-commit
        stages: [commit-msg]
        args: [--verbose]
```

### DevOps

Como parte de la adopción de las mejores prácticas de la industria se ha decidido implementar un pipeline de Integración Continua (CI) en cada proyecto haciendo uso de GitHub Actions. Dicho pipeline debe ejecutar validaciones automáticas en cada push y pull request cuya rama destino sea development, qa o main. Ejemplo:

```yaml
name: lines-counter-continuous-integration

on:
  push:
    branches:
      - development
      - qa
      - main
  pull_request:
    branches:
      - development
      - qa
      - main

jobs:
  continuous-integration:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Run linter
        run: |
          ruff check --fix

      - name: Run tests
        run: |
          python -m unittest discover -s tests -p "*_tests.py"
```

Con el uso de esta práctica deseamos garantizar que todas las modificaciones sean revisadas y validadas de forma automática antes de su integración.
