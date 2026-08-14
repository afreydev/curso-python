# Curso de programación básica con Python

Curso introductorio de 10 sesiones de 2 horas cada una, desarrollado para la **Fundación FightPlus** como parte de su programa de desarrollo de capacidades deportivas y de ingeniería de alto nivel. Todo el material está en notebooks (`.ipynb`) para trabajarse en **Google Colab**, y se recomienda guardarlos en **Google Drive**.

No se requiere instalar nada: solo una cuenta de Google para usar Colab.

---

## 📁 Contenido de esta carpeta

Por cada sesión (de la 1 a la 10) hay **dos notebooks**:

- `sesionXX_<tema>.ipynb` → contenido teórico de la sesión, con explicaciones y ejemplos ejecutables.
- `sesionXX_ejercicio.ipynb` → un ejercicio guiado y sencillo relacionado con el tema de esa sesión, con código para completar (marcado con `___`) y un reto extra opcional.

La **Sesión 0** es una guía de preparación del entorno y no tiene notebook de ejercicio aparte.

| # | Notebook de teoría | Tema principal |
|---|---|---|
| 0 | `sesion00_colab_entorno.ipynb` | Guía de Google Colab: descargar los notebooks desde GitHub, subirlos a Drive, ejecutar celdas, montar Drive, tipos de datos básicos |
| 1 | `sesion01_intro_entorno.ipynb` | Introducción a Python, arquitectura básica de un computador, variables, operadores, `input()` |
| 2 | `sesion02_control_I.ipynb` | Condicionales (`if`/`elif`/`else`), bucle `while` |
| 3 | `sesion03_control_II.ipynb` | Bucle `for`, `range()`, `break`/`continue`, bucles anidados |
| 4 | `sesion04_estructuras_datos_I.ipynb` | Listas y tuplas |
| 5 | `sesion05_estructuras_datos_II.ipynb` | Diccionarios, conjuntos (sets), comprensión de listas |
| 6 | `sesion06_funciones_I.ipynb` | Funciones, parámetros, retorno, alcance de variables |
| 7 | `sesion07_funciones_II.ipynb` | `*args`, `**kwargs`, funciones lambda, `map`/`filter` |
| 8 | `sesion08_errores_archivos.ipynb` | Manejo de errores (`try`/`except`), archivos de texto y CSV |
| 9 | `sesion09_git_elemental.ipynb` | Introducción a Git y GitHub (uso elemental) |
| 10 | `sesion10_proyecto_final.ipynb` | Repaso general y proyecto final integrador |

---

## ▶️ Cómo usar los notebooks

👉 **Si es tu primera vez, empieza por `Sesiones/sesion00_colab_entorno.ipynb`**: ahí está el paso a paso completo (descargar desde GitHub, subir a Drive, abrir con Colab, ejecutar celdas y montar Drive). Resumen rápido:

1. **Descarga el curso:** botón verde `<> Code` → `Download ZIP` en esta página de GitHub, y descomprime el archivo.
2. **Sube la carpeta a Google Drive** (por ejemplo, dentro de una carpeta llamada `curso_python`).
3. Entra a [Google Colab](https://colab.research.google.com/).
4. Abre un notebook desde `Archivo > Abrir cuaderno > Google Drive`, o haz doble clic sobre el archivo `.ipynb` en Drive y elige abrir con Google Colab.
5. Ejecuta las celdas en orden, de arriba hacia abajo, con `Shift + Enter`.

> También puedes abrir los notebooks directamente desde GitHub con `Archivo > Abrir cuaderno > GitHub` y buscando `afreydev/curso-python`. En ese caso, usa enseguida `Archivo > Guardar una copia en Drive` para no perder tu trabajo.

**Recomendación de flujo por sesión:**
1. Abre y trabaja primero el notebook de teoría (`sesionXX_<tema>.ipynb`).
2. Al final de cada uno hay ejercicios de práctica para resolver ahí mismo.
3. Luego abre el notebook `sesionXX_ejercicio.ipynb` para reforzar con un ejercicio guiado adicional.

---

## 🧑‍🏫 Público objetivo

Curso diseñado para participantes de la Fundación FightPlus, dentro de su línea de formación en capacidades deportivas y de ingeniería de alto nivel.

---

## ✅ Requisitos previos

- Una cuenta de Google (para usar Colab y Drive).
- Para la Sesión 9 (Git), es recomendable crear una cuenta gratuita en [GitHub](https://github.com) antes de la sesión.

---

## 🗂️ Estructura sugerida de carpetas en Drive

```
curso_python/
├── sesion00_colab_entorno.ipynb
├── sesion01_intro_entorno.ipynb
├── sesion01_ejercicio.ipynb
├── sesion02_control_I.ipynb
├── sesion02_ejercicio.ipynb
├── ...
├── sesion10_proyecto_final.ipynb
└── sesion10_ejercicio.ipynb
```

---

## 📌 Notas

- Los notebooks de teoría incluyen, al final, ejercicios de práctica sin solución para resolver en clase o como tarea.
- Los notebooks de ejercicio tienen espacios marcados con `___` para completar, y un reto extra opcional al final.
- La Sesión 9 usa comandos de Git anteponiendo `!` (por ejemplo `!git status`), que es la forma de ejecutar comandos de terminal dentro de una celda de Colab. Fuera de Colab (por ejemplo, en tu computador), estos mismos comandos se usan sin el `!`.
