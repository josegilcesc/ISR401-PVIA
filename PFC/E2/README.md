# TA-PFC-02 — Proyecto Fin de Curso (Entrega 2)

## Estructura principal (`PFC/E2/`)

PFC/E2/
├── main.tex
├── main.pdf                                      # PDF generado al compilar main.tex
├── README.md                                     # Comandos de compilación pdflatex + bibtex
├── referencias.bib                               # Las 14 referencias IEEE de la E1
├── datos/
│   ├── cuestionario_cajeros.csv
│   ├── cuestionario_administrador.csv
│   ├── cuestionario_clientes.csv
│   ├── codificacion_abiertas.csv
│   └── moscow.csv
├── evidencias/
│   ├── Extracto del cuestionario ejecutado.pdf
│   └── Extracto de la guia de observacion.pdf       # Versión cronometrada en PDF
├── figuras/
│   └── casos-de-uso-2-pvia.png                   # Diagrama UML de CU-01 a CU-10
└── secciones/
    ├── 01-ficha-vision-e2.tex                    # Líneas base OBN-01 a OBN-04 + Tabla Likert
    ├── 05-observacion-obs01.tex                  # Tabla y síntesis de OBS-01 (cronometrada)
    ├── 06-respuestas-abiertas.tex                # Síntesis de las 28 respuestas abiertas
    ├── 07-priorizacion-moscow.tex                # Matriz MoSCoW (27 requisitos)
    ├── 08-requisitos-funcionales.tex             # RF-01 a RF-20 con fuente y EARS
    ├── 09-conflictos-dependencias.tex            # CF-01 a CF-03 y dependencias
    ├── 10-casos-de-uso.tex                       # Figura + especificación CU-01 a CU-10
    └── conclusiones/
        └── conclusiones-e2.tex                   # 4 conclusiones individuales + Declaración IA

## Instrucciones de compilación
Compilador: `pdflatex` + `bibtex` (TeX Live o MiKTeX con paquetes `babel`, `graphicx`, `booktabs`, `hyperref`, `amsmath`).

```bash
pdflatex main.tex
biber main
pdflatex main.tex
pdflatex main.tex
```
