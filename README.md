# IA4SEbook

Libro docente abierto sobre Inteligencia Artificial aplicada a la Ingeniería del Software.

- Sitio web: https://ccacheroc.github.io/IA4SEbook/
- PDF del libro: [`assets/IA4SEbook.pdf`](assets/IA4SE.pdf)

## Estructura del repositorio

- `latex/src/`: fuentes LaTeX del libro.
- `latex/figures/`: figuras.
- `latex/bib/`: bibliografía.
- `assets/IA4SEbook.pdf`: PDF compilado del libro.
- `index.md` y demás archivos Markdown: sitio web con el tema Just the Docs.

## Cómo compilar el libro

Desde la carpeta `latex/src/`:

```bash
latexmk -pdf main.tex
```
El PDF resultante (main.pdf) debe renombrarse a IA4SE.pdf y copiarse a assets/.

## Cómo contribuir

Lee con atención el archivo (CONTRIBUTING.md)

## Licencias
- Código, scripts y configuración: licencia MIT (ver `LICENSE`).
- Contenido del libro (texto, figuras, ejercicios): licencia CC BY-SA 4.0 (ver `LICENSE-content`).

