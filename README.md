# Sistema de Diplomas Digitales para Reconocimiento en la Comunidad Canva

## Introducción: Una Semilla para la Innovación

Este proyecto comenzó como una idea de **Iyari Cancino Gomez**: crear un sistema que premie y reconozca los logros alcanzados por usuarios y por la IA al colaborar en la creación de experiencias interactivas, como el explorador del Sistema Solar 3D.
La semilla fue plantada por Iyari Cancino Gomez, y con la ayuda de Copilot, la comunidad puede contribuir a hacerla crecer, mejorarla y adaptarla a diversos entornos.

## Filosofía del Proyecto

- **Colaboración abierta:** Nadie termina el trabajo solo, lo hacemos juntos, aportando ideas, ejemplos y mejoras.
- **Tecnología libre:** El ejemplo parte de Canvas, pero cada quien puede elegir la tecnología que prefiera (Canvas, WebGL, Three.js, Babylon.js, etc.).
- **Reconocimiento compartido:** Los diplomas pueden ser generados para cualquier proyecto que surja de esta colaboración, reconociendo tanto al usuario como a la IA y a quienes contribuyan.

## ¿Cómo empezar?

1. Usa el ejemplo base (Canvas) para crear tu propia versión del explorador 3D o proyecto interactivo.
2. Adapta el sistema de diplomas digital para reconocer tus logros, los de tu equipo y de la IA.
3. Comparte tus mejoras, ideas y ejemplos en este repositorio para que otros puedan aprender y aportar.

## Ejemplo base

Puedes encontrar el ejemplo base en el archivo `explorador_sistema_solar.html`.

---

# Simple Calculator

A Python-based calculator application providing basic arithmetic operations.

## Features

- Addition
- Subtraction
- Multiplication
- Division (with zero-division handling)
- Power/Exponentiation

## Usage

### Interactive Mode

Run the calculator in interactive mode:

```bash
python calculator.py
```

### As a Module

Import and use the calculator functions in your own code:

```python
from calculator import add, subtract, multiply, divide, power

result = add(5, 3)  # Returns 8
result = divide(10, 2)  # Returns 5.0
result = power(2, 3)  # Returns 8
```

## Running Tests

Run the test suite using unittest:

```bash
python -m unittest test_calculator.py
```

Or run tests with verbose output:

```bash
python -m unittest test_calculator.py -v
```

## Requirements

- Python 3.6 or higher

## Error Handling

The calculator includes proper error handling:
- Division by zero raises a `ValueError`
- Invalid inputs are caught and reported to the user
