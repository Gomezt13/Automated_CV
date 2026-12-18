<div align="center">

# 📄 CV Automatizado

**Currículum Vitae generado desde Google Sheets con R Markdown y LaTeX**

[![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white)](https://www.r-project.org/)
[![R Markdown](https://img.shields.io/badge/R%20Markdown-4B8BBE?style=flat-square&logo=markdown&logoColor=white)](https://rmarkdown.rstudio.com/)
[![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=flat-square&logo=latex&logoColor=white)](https://www.latex-project.org/)
[![Google Sheets](https://img.shields.io/badge/Google%20Sheets-34A853?style=flat-square&logo=googlesheets&logoColor=white)](https://docs.google.com/spreadsheets/)
[![Awesome CV](https://img.shields.io/badge/Template-Awesome%20CV-1F425F?style=flat-square)](https://github.com/posquit0/Awesome-CV)

</div>

---

## ✨ ¿Qué es?

Un flujo de trabajo que **separa el contenido del diseño**. La información personal y profesional vive en una hoja de cálculo de Google Sheets; el diseño vive en LaTeX. Al renderizar, R consulta los datos, los procesa y genera el PDF final —incluyendo un anexo con los **certificados y constancias** que respaldan cada entrada.

```text
┌──────────────────┐      ┌────────────┐      ┌──────────────┐      ┌────────────┐
│  Google Sheets   │ ───▶ │  R / R Markdown │ ───▶ │ LaTeX (Awesome CV) │ ───▶ │  cv-gomez.pdf  │
│     (datos)      │      │  (procesa) │      │   (diseña)   │      │  CV + anexo │
└──────────────────┘      └────────────┘      └──────────────┘      └────────────┘
                                 ▲
                                 │  docs/  ·  evidencia en PDF
```

---

## 🗂️ Estructura

```text
Automated_CV/
├── cv-gomez.Rmd        ← documento principal (datos + secciones)
├── awesome-cv.cls      ← clase LaTeX: tipografía, márgenes, estilo
├── packages.bib        ← referencias bibliográficas
├── fonts/              ← fuentes Roboto y FontAwesome
├── docs/               ← respaldos en PDF (no versionado)
│   ├── education/      ← títulos y grados        (código 1.1)
│   ├── training/       ← cursos y capacitaciones (código 2.3)
│   ├── honors/         ← reconocimientos        (código 5.1)
│   ├── extension/      ← eventos académicos     (código 9.2)
│   ├── skills/         ← idiomas y software     (código 8.0 / 8.1)
│   └── info/           ← foto, DNI, licencia
└── .gitignore
```

---

## ⚙️ Cómo funciona

| Hoja en Google Sheets | Sección del CV |
| :--- | :--- |
| `info` | Perfil profesional e intereses |
| `education` | Formación universitaria |
| `jobs` | Experiencia profesional |
| `training` | Capacitaciones, idiomas |
| `projects` | Proyectos |
| `honors` | Reconocimientos |
| `extension` | Participación en eventos |
| `skills` | Habilidades técnicas y software |
| `references` | Referencias |

Cada fila se filtra por la columna `SORT` (qué sección la muestra), por `lg` (`bt` = ambos idiomas, `sp` = español) y las fechas se convierten automáticamente en rangos legibles (`2020-01-01 al 2023-06-30 (3a 5m 29d)`).

### 📑 CV documentado

Con `params$info = TRUE` el mismo documento añade páginas con los respaldos de `docs/`. La función `print_docs()` selecciona los PDF según el código en el nombre del archivo y `\fitdoc` los escala y centra al tamaño de página. Los documentos con contenido girado se enderezan con las reglas de `doc_rotations`.

> Convención de nombres: `AAAA_código_descripcion.pdf` — p. ej. `2025_2.3_Curso_Fao.pdf`

---

## 🚀 Uso

**Requisitos:** R, R Markdown, LaTeX con **XeLaTeX** y las fuentes de `fonts/`.

```r
# Paquetes de R
install.packages(c("vitae", "googlesheets4", "tidyverse",
                   "kableExtra", "pdftools"))
```

```r
# Generar el CV
rmarkdown::render("cv-gomez.Rmd")
```

**Para actualizar el CV:** edita la hoja de cálculo → vuelve a renderizar. Nada más.

> 🔐 `docs/` puede contener información personal y está excluido del repositorio mediante `.gitignore`.

---

## 🛠️ Tecnologías

`R` · `R Markdown` · `vitae` · `googlesheets4` · `LaTeX / XeLaTeX` · `Awesome CV` · `BibTeX` · `pdftools` · `Git`

<div align="center"><sub>Información → CV → Documento de respaldo · actualizable y reproducible</sub></div>
