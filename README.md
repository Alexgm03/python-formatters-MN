# Actividad Extracurricular 04B

## Objetivo

Probar diferentes formatters para Python y comparar sus resultados.

## ¿Qué es un formatter?

Un formatter es una herramienta que reorganiza automáticamente el código fuente siguiendo reglas de estilo establecidas, mejorando la legibilidad y manteniendo una apariencia uniforme entre distintos desarrolladores.

## Formatters utilizados

### 1. Black

Instalación

```bash
pip install black
```

Uso

```bash
black ejemplo.py
```

Características

- Muy utilizado.
- Sigue un estilo fijo.
- No requiere configuración.

---

### 2. autopep8

Instalación

```bash
pip install autopep8
```

Uso

```bash
autopep8 --in-place ejemplo.py
```

Características

- Corrige errores del estándar PEP8.
- Es sencillo de utilizar.

---

### 3. YAPF

Instalación

```bash
pip install yapf
```

Uso

```bash
yapf -i ejemplo.py
```

Características

- Desarrollado por Google.
- Permite mayor personalización.

---

### 4. Ruff Formatter

Instalación

```bash
pip install ruff
```

Uso

```bash
ruff format ejemplo.py
```

Características

- Muy rápido.
- Integra formatter y linter.
- Es uno de los más utilizados actualmente.

---

## Comparación

| Formatter | Fácil de usar | Configurable | Rapidez |
|------------|---------------|--------------|----------|
| Black | Sí | Baja | Alta |
| autopep8 | Sí | Media | Alta |
| YAPF | Sí | Alta | Alta |
| Ruff | Sí | Media | Muy alta |

---

## Conclusiones

- Todos los formatters permiten mejorar la presentación del código.
- Black ofrece un estilo uniforme y ampliamente adoptado.
- autopep8 es útil para adaptar el código al estándar PEP8.
- YAPF permite un mayor nivel de personalización.
- Ruff Formatter destaca por su velocidad y por integrar herramientas adicionales para el análisis del código.