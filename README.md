# Risk Management

Plan de gestión de riesgos para un Sistema de Gestión Académica Universitaria. Proyecto académico individual desarrollado en Ingeniería en Informática, Duoc UC (2025), con un enfoque cualitativo y cuantitativo basado en buenas prácticas de PMBOK e ISO 31000.

## Contexto y objetivo

El caso de estudio considera un sistema destinado a digitalizar la matrícula, el registro de notas, la asistencia, los reportes y la comunicación institucional. El objetivo del trabajo es identificar, evaluar y priorizar los riesgos del proyecto TI, definir respuestas y responsables, y estimar la incertidumbre asociada a actividades críticas.

El repositorio contiene el plan de gestión, sus anexos y los notebooks originales. No corresponde a una implementación del sistema académico.

## Análisis cualitativo

Se identificaron diez riesgos relacionados con plazos, integración, pérdida de datos, requerimientos, presupuesto, adopción, seguridad, proveedores, errores en producción y estabilidad del sistema.

La evaluación utiliza una escala de probabilidad (P) e impacto (I) de 1 a 3, con nivel de riesgo `NR = P × I`.

| Nivel | Rango | Riesgos identificados |
| --- | --- | ---: |
| Bajo | 1–3 | 0 |
| Medio | 4–6 | 9 |
| Alto | 7–9 | 1 |

El riesgo de mayor prioridad corresponde a retrasos en el desarrollo (NR = 9). El plan propone reforzar recursos y monitorear semanalmente el avance. Para los demás riesgos se definen controles, acciones de mitigación y responsables según su naturaleza.

- [Matriz de riesgos](academic-management-system/risk-assessment/Risk_Matrix.docx)
- [Estructura de desglose de riesgos (RBS/EDR)](academic-management-system/risk-assessment/RBS.png)

## Análisis cuantitativo

### PERT

Se estima la duración esperada de actividades mediante tres escenarios: optimista (O), más probable (M) y pesimista (P).

`TE = (O + 4 × M + P) / 6`

| Actividad | O (días) | M (días) | P (días) | TE (días) |
| --- | ---: | ---: | ---: | ---: |
| Migración de datos históricos | 2 | 5 | 10 | 5,33 |
| Desarrollo del módulo de matrícula | 3 | 6 | 9 | 6,00 |
| Pruebas de integración | 1 | 3 | 7 | 3,33 |

[Tabla PERT original](academic-management-system/quantitative-analysis/PERT.png)

### Simulación Monte Carlo

El notebook utiliza NumPy para generar 1.000 duraciones aleatorias de migración de datos mediante una distribución triangular con parámetros 2, 5 y 10 días. Matplotlib representa la distribución y los umbrales de 6 y 7 días.

| Indicador | Resultado guardado en el notebook |
| --- | ---: |
| Media | 5,66 días |
| Desviación estándar | 1,68 días |
| Escenarios de hasta 6 días | 60,60 % |
| Escenarios superiores a 7 días | 21,60 % |

El plan propone incorporar un día de contingencia. La presentación final registra una media de 5,74 días y una desviación de 1,67 días; el notebook no fija una semilla aleatoria, por lo que los resultados pueden variar entre ejecuciones. Se conservan los resultados de cada fuente sin modificarlos. Las estimaciones PERT y Monte Carlo utilizan métodos distintos y no tienen por qué coincidir.

[Notebook Monte Carlo](academic-management-system/quantitative-analysis/Monte_Carlo.ipynb)

### Árbol de decisiones

El análisis compara la integración paralela y secuencial de módulos. El diagrama también contempla la opción de no realizar la integración. El informe selecciona la integración secuencial para priorizar la detección temprana de errores, la estabilidad y el control del proceso. Las probabilidades son supuestos del caso académico, no resultados empíricos de un sistema en producción.

[Árbol de decisiones original](academic-management-system/quantitative-analysis/Decision_Tree.png)

## Planificación y seguimiento

- [Matriz RACI en Python](academic-management-system/project-planning/RACI_Matrix.ipynb): asignación de responsabilidades para ocho actividades y siete roles, con Pandas y Plotly.
- [WBS](academic-management-system/project-planning/WBS.png): desglose del trabajo del proyecto.
- [Cronograma](academic-management-system/project-planning/Risk_Schedule.png): planificación de la identificación, mitigación y seguimiento de riesgos durante ocho semanas.

El informe final define indicadores de seguimiento, frecuencias y responsables: cumplimiento de cronograma por sprint, errores de integración, incidentes de respaldo y restauración, vulnerabilidades, desviación presupuestaria y cambios de requerimientos.

## Tecnologías y herramientas

Python, Jupyter Notebook / Google Colab, NumPy, Matplotlib, Pandas, Plotly y Kaleido. Técnicas de gestión: matriz de probabilidad e impacto, RBS, WBS, RACI, PERT, árbol de decisiones y simulación Monte Carlo.

## Ejecución de los notebooks

Abrir los notebooks en Google Colab o Jupyter y ejecutar sus celdas. No requieren datasets externos: los parámetros y la matriz se encuentran definidos en el código.

En un entorno local, instalar las dependencias:

```bash
pip install numpy matplotlib pandas plotly kaleido jupyter
```

La matriz RACI incluye una celda de instalación y genera `matriz_raci.png` mediante Kaleido. La exportación de imágenes puede requerir un navegador Chrome compatible, según la versión de Kaleido. Las dependencias no están fijadas a versiones específicas en los notebooks originales. No se realizó una nueva ejecución para esta publicación.

## Documentación

- [Informe final de gestión de riesgos](academic-management-system/documentation/Risk_Management_ET.pdf)
- [Presentación final](academic-management-system/documentation/Risk_Management_Presentation.pdf)

El informe integra las tres evaluaciones parciales. Los anexos se conservan como entregables de las distintas etapas del proyecto, evitando duplicar versiones anteriores de los informes.

## Estructura

```text
risk-management/
├── academic-management-system/
│   ├── quantitative-analysis/
│   │   ├── Monte_Carlo.ipynb
│   │   ├── PERT.png
│   │   └── Decision_Tree.png
│   ├── risk-assessment/
│   │   ├── Risk_Matrix.docx
│   │   └── RBS.png
│   ├── project-planning/
│   │   ├── RACI_Matrix.ipynb
│   │   ├── Risk_Schedule.png
│   │   └── WBS.png
│   └── documentation/
│       ├── Risk_Management_ET.pdf
│       └── Risk_Management_Presentation.pdf
└── README.md
```
