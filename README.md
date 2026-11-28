# Estudiando las Categorías Localmente Presentables

Estructura LaTeX modular para la monografía de Trabajo Final de Teoría de Categorías (Universidad Nacional de Colombia), basada en el Capítulo 0 y Capítulo 1 de **Adámek & Rosický**, *Locally Presentable and Accessible Categories* (1994) y alineada con los objetivos planteados en el proyecto.

## Estructura de directorios

```text
Trabajo Final T. Categorias/
├── main.tex                       # Documento maestro (clase book, frontmatter/mainmatter/backmatter)
├── config/
│   ├── preamble.tex               # Paquetes matemáticos, babel en español, amsthm, cleveref, tikz-cd
│   ├── macros.tex                 # Macros de teoría de categorías, matemáticas puras y notas editoriales
│   └── bibliography.sty           # Configuración de biblatex/biber en español (basada en my_biblatex.sty)
├── bibliografia/
│   └── referencias.bib            # Bibliografía principal (AR94, GU71, MP89, Law63, Ros11, Fre64, etc.)
├── portada/
│   └── portada.tex                # Portada institucional
└── capitulos/
    ├── cap0_introduccion/         # Motivación, Estado del arte y Objetivos (migrados del Proyecto)
    ├── cap1_preliminares/         # Preliminares categóricos (AR94 Cap. 0) y Teoremas de Freyd
    ├── cap2_localmente_presentables/  # Objetivo 1 (AR94 Secciones 1.A y 1.B)
    ├── cap3_teorema_representacion/   # Objetivo 2 (AR94 Sección 1.C)
    ├── cap4_propiedades_y_adjuntos/   # Objetivo 3 y propiedades (AR94 Secciones 1.D y 1.E)
    └── cap5_aplicaciones_y_conclusiones/ # Aplicaciones (Grp -> Set, Ban, Hil, etc.) y conclusiones
```

## Compilación

Con `latexmk` (recomendado):

```bash
latexmk -pdf -interaction=nonstopmode main.tex
```

O manualmente con `pdflatex` y `biber`:

```bash
pdflatex main.tex
biber main
pdflatex main.tex
pdflatex main.tex
```

## Convenciones de la plantilla

- **Entornos en español** (numerados por sección y compartiendo contador): `theorem`/`teorema`, `proposition`/`proposicion`, `lemma`/`lema`, `corollary`/`corolario`, `definition`/`definicion`, `notation`/`notacion`, `example`/`ejemplo`, `counterexample`/`contraejemplo`, `remark`/`observacion`, `exercise`/`ejercicio`, `proof`/`demostracion`.
- **Referencias cruzadas**: usar `\Cref{...}` / `\cref{...}` (de `cleveref`, configurado en español) o los alias heredados del proyecto (`\thmref`, `\defref`, `\propref`, `\corref`, `\lemref`, `\exmref`, `\remref`).
- **Notas colaborativas**: `\ford{...}`, `\santiago{...}`, `\sergio{...}` y `\pendiente{...}` (basadas en `todonotes`). Para ocultar todas las notas en la versión final, basta añadir `disable` a las opciones de `todonotes` en `config/preamble.tex`.
