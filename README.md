# Estudiando las Categorías Localmente Presentables

Estructura LaTeX modular para la monografía de Trabajo Final de Teoría de Categorías (Universidad Nacional de Colombia), diseñada para mantenerse en **máximo 20 páginas** manteniendo el rigor matemático de **Adámek & Rosický**, *Locally Presentable and Accessible Categories* (1994), Capítulo 0 y Capítulo 1 (`1.A`–`1.D`).

## Estructura de directorios

```text
Trabajo Final T. Categorias/
├── main.tex
├── config/
│   ├── preamble.tex
│   ├── macros.tex
│   └── bibliography.sty
├── bibliografia/
│   └── referencias.bib
├── portada/
│   └── portada.tex
└── capitulos/
    ├── sec0_introduccion.tex
    ├── sec1_preliminares_freyd.tex
    ├── sec2_localmente_presentables/
    │   ├── sec2_1_presentabilidad_dirigidos.tex
    │   ├── sec2_2_criterio_generador_fuerte.tex
    │   └── sec2_3_densidad_completitud.tex
    ├── sec3_teorema_representacion/
    │   ├── sec3_1_ortogonalidad_reflexion.tex
    │   ├── sec3_2_cocompletaciones_libres.tex
    │   └── sec3_3_teorema_representacion.tex
    ├── sec4_adjuntos_y_aplicacion/
    │   ├── sec4_1_teorema_funtor_adjunto.tex
    │   ├── sec4_2_comparacion_freyd.tex
    │   └── sec4_3_ejemplo_grupos_libres.tex
    └── sec5_conclusiones.tex
```

## Compilación

```bash
latexmk -pdf -interaction=nonstopmode main.tex
```
