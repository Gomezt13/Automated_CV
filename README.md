# CV Automatizado

Sistema para la **gestión y generación automatizada de un Currículum Vitae**, utilizando **Google Sheets como fuente de datos**, R Markdown y LaTeX.

El proyecto busca separar la **información personal y profesional** del diseño y estructura del CV. De esta manera, la información puede mantenerse actualizada desde Google Sheets y utilizarse para generar el documento de manera automatizada.

Además, el proyecto incorpora una estructura para almacenar y organizar la **documentación que respalda la información incluida en el CV**, como certificados, constancias, títulos y otros documentos.

---

## 🎯 Objetivo

El objetivo del proyecto es crear un flujo de trabajo que permita:

* Mantener la información del CV centralizada en Google Sheets.
* Automatizar la generación del CV.
* Mantener separado el contenido de la presentación y el diseño.
* Reutilizar la información para diferentes versiones del CV.
* Organizar la documentación que respalda la experiencia y formación.
* Mantener el proyecto versionado mediante Git.
* Facilitar futuras actualizaciones sin modificar manualmente todo el documento.

---

## 🧩 Funcionamiento general

El proyecto utiliza **Google Sheets como fuente de información**.

El flujo general es:

```text
                         GOOGLE SHEETS
                              │
                              │
                              ▼
                    ┌──────────────────┐
                    │   Información    │
                    │   del candidato  │
                    └────────┬─────────┘
                             │
                             │
                             ▼
                          R / Rmd
                             │
                             │
                    Procesamiento de datos
                             │
                             ▼
                          LaTeX
                             │
                ┌────────────┴────────────┐
                │                         │
                ▼                         ▼
           archivo.cls              archivo.bib
                │                         │
                └────────────┬────────────┘
                             │
                             ▼
                       Compilación
                             │
                             ▼
                           CV.pdf
```

La información almacenada en Google Sheets es consultada desde R y posteriormente procesada para incorporarla al documento.

`archivo.Rmd` actúa como archivo principal del CV, mientras que `archivo.cls` contiene la configuración y el diseño del documento en LaTeX.

---

## 📁 Estructura del proyecto

```text
cv/
│
├── docs/
│   ├── Formacion_Academica/
│   │   ├── Titulos/
│   │   ├── Grados/
│   │   └── Constancias/
│   │
│   ├── Cursos_y_Certificaciones/
│   │   ├── Cursos/
│   │   ├── Certificados/
│   │   └── Diplomas/
│   │
│   ├── Experiencia_Profesional/
│   │   ├── Constancias/
│   │   └── Certificados/
│   │
│   ├── Investigacion/
│   │   ├── Publicaciones/
│   │   ├── Congresos/
│   │   └── Proyectos/
│   │
│   └── Otros/
│
├── fonts/
│   └── ... 
│
├── archivo.cls
├── archivo.Rmd
├── archivo.bib
├── .gitignore
└── README.md
```

> La estructura de `docs/` es orientativa y puede adaptarse a las necesidades del proyecto.

---

## 📂 Carpeta `docs/`

La carpeta `docs/` está destinada a almacenar la **documentación de respaldo** del CV.

A diferencia de los archivos fuente utilizados para generar el documento, estos archivos representan la evidencia documental de la información registrada en el currículum.

Por ejemplo:

```text
docs/
│
├── Formacion_Academica/
│   ├── Titulo_Profesional.pdf
│   ├── Grado_Bachiller.pdf
│   └── Constancia_Estudios.pdf
│
├── Cursos_y_Certificaciones/
│   ├── Curso_R.pdf
│   ├── Curso_Python.pdf
│   └── Certificado_XXXX.pdf
│
└── Experiencia_Profesional/
    ├── Constancia_Practicas.pdf
    └── Certificado_Trabajo.pdf
```

Esto permite que, cuando sea necesario presentar un **CV documentado**, la información del CV pueda relacionarse con los documentos que la respaldan.

### ⚠️ Documentación personal

Los documentos almacenados en `docs/` pueden contener información personal o sensible. Por este motivo, **no necesariamente deben ser incluidos en el repositorio público de GitHub**.

En un repositorio público se recomienda utilizar un `.gitignore` para excluir la documentación personal:

```gitignore
docs/
```

De esta manera, la estructura puede existir localmente sin publicar los documentos privados.

---

## 📄 Archivos fuente

### `archivo.Rmd`

Es el archivo principal del proyecto.

Contiene la estructura del CV y utiliza los datos obtenidos desde Google Sheets para construir automáticamente las diferentes secciones.

### `archivo.cls`

Contiene la configuración de la clase LaTeX utilizada para definir aspectos como:

* Tipografía.
* Márgenes.
* Encabezados.
* Secciones.
* Formato de fechas.
* Espaciado.
* Elementos visuales.
* Estructura general del documento.

### `archivo.bib`

Contiene las referencias bibliográficas utilizadas en el CV, especialmente para publicaciones, investigaciones u otros trabajos académicos.

### `fonts/`

Contiene las fuentes tipográficas utilizadas durante la generación del documento.

---

## 🔄 Actualización del CV

Una actualización típica del CV sigue este flujo:

```text
Agregar / modificar información
             │
             ▼
       Google Sheets
             │
             ▼
       Ejecutar R Markdown
             │
             ▼
       Procesamiento de datos
             │
             ▼
        Generación LaTeX
             │
             ▼
          CV.pdf
             │
             ▼
        Revisar resultado
```

Por ejemplo, si se agrega una nueva experiencia profesional, en lugar de modificar manualmente el CV, se registra la información correspondiente en Google Sheets y posteriormente se vuelve a generar el documento.

---

## 📑 CV documentado

Una de las finalidades del sistema es permitir la preparación de un **CV documentado**.

La información registrada en Google Sheets puede corresponder a documentos almacenados en `docs/`.

Conceptualmente:

```text
Google Sheets
     │
     ├── Formación académica
     │        └── docs/Formacion_Academica/
     │
     ├── Cursos
     │        └── docs/Cursos_y_Certificaciones/
     │
     ├── Experiencia
     │        └── docs/Experiencia_Profesional/
     │
     └── Investigación
              └── docs/Investigacion/
```

Esto permite mantener una relación lógica entre:

**información → CV → documento de respaldo**

y facilita la preparación de expedientes cuando sea necesario presentar documentación adicional.

---

## 🛠️ Tecnologías

* **R**
* **R Markdown**
* **LaTeX**
* **Google Sheets**
* **BibTeX**
* **MiKTeX**
* **Git**
* **GitHub**

---

## 📦 Archivos generados

Los archivos generados durante la compilación no forman parte del código fuente del proyecto.

Por ejemplo:

```text
*.pdf
*.log
*.aux
*.out
*.synctex.gz
```

Estos archivos se encuentran excluidos mediante `.gitignore`.

El repositorio se centra principalmente en conservar:

```text
Código fuente
     +
Configuración
     +
Datos / conexión
     +
Recursos necesarios
```

y no los resultados temporales de compilación.

---

## 🚀 Reproducibilidad

Para generar el CV desde otra instalación será necesario disponer de:

1. R
2. R Markdown
3. LaTeX / MiKTeX
4. Las fuentes utilizadas por el proyecto
5. Acceso a la fuente de datos de Google Sheets
6. Las dependencias de R requeridas

Una vez configurado el entorno, `archivo.Rmd` puede utilizarse para generar nuevamente el CV.

---

## 📌 Concepto del proyecto

El proyecto busca evolucionar de un CV estático hacia un sistema de **gestión automatizada del currículum**, donde la información, documentación y presentación se mantienen organizadas y separadas.

```text
                  ┌─────────────────┐
                  │  Google Sheets  │
                  │   Información   │
                  └────────┬────────┘
                           │
                           ▼
                  ┌─────────────────┐
                  │       R/Rmd     │
                  │   Automatización│
                  └────────┬────────┘
                           │
                           ▼
                  ┌─────────────────┐
                  │      LaTeX      │
                  │     Diseño      │
                  └────────┬────────┘
                           │
                           ▼
                       CV final


                  ┌─────────────────┐
                  │      docs/      │
                  │ Documentación   │
                  │    de respaldo  │
                  └─────────────────┘
```

El resultado es un flujo de trabajo que permite **actualizar, generar y documentar el CV de forma organizada y reproducible**.
