# Escalabilidad y gobernanza de inteligencia artificial

**Actividad 9 · Gestión de Proyectos de Inteligencia Artificial · Universidad Tecmilenio**

## 1. Descripción del proyecto

Esta actividad propone la evolución del prototipo de evaluación experimental de riesgo crediticio desarrollado en la [Fase II](https://github.com/miguelalejandreperez-rgb/riesgo-crediticio-fase-ll) hacia una arquitectura escalable, con costos controlados y principios de inteligencia artificial responsable.

El caso de estudio corresponde a una institución bancaria mexicana ficticia. La propuesta busca reutilizar los activos tecnológicos existentes, incrementar la capacidad de procesamiento bajo demanda y establecer controles técnicos, éticos y legales antes de considerar una implementación productiva.

> **Alcance:** ejercicio académico teórico-aplicado. No se modifica el código de la Fase II, no se realizan nuevas pruebas de carga y no se despliega infraestructura en Render. El modelo no está autorizado ni validado para tomar decisiones crediticias reales.

## 2. Objetivos

- Analizar la arquitectura actual e identificar limitaciones de capacidad, disponibilidad y seguridad.
- Comparar estrategias de escalamiento vertical, horizontal fijo y horizontal elástico.
- Proyectar costos y desempeño mediante un enfoque FinOps que preserve los objetivos de servicio.
- Evaluar riesgos técnicos, éticos y legales, incluyendo métricas de equidad (fairness).
- Definir un plan de escalamiento responsable con criterios de avance y detención.

## 3. Arquitectura actual y propuesta

![Comparación de arquitectura actual de Fase II y arquitectura propuesta en Render](03_Diagrama_Arquitectura.png)

| Componente | Arquitectura actual | Arquitectura propuesta |
| --- | --- | --- |
| Entorno | GitHub Codespaces | Render PaaS |
| Despliegue | Una instancia Docker | 2–3 réplicas Docker sin estado |
| Aplicación | HTML, CSS, JavaScript y FastAPI | Reutilización de la aplicación y sus contratos REST |
| Modelo | HistGradientBoostingClassifier | Conservación del modelo, con versionado y controles |
| Escalamiento | Capacidad de una instancia | Balanceo de carga y autoescalado |
| Seguridad | Acceso privado de Codespaces; sin autenticación propia | TLS, autenticación, roles y gestión de secretos |
| Operación | Pruebas funcionales y GitHub Actions | Monitoreo, alertas, FinOps, trazabilidad y reversión de versiones |

El rediseño prioriza una estrategia horizontal elástica, evitando infraestructura innecesariamente compleja y conservando la inversión realizada durante la Fase II.

## 4. Resultados proyectados y propuesta de valor

| Indicador | 10 mil predicciones/mes | 100 mil predicciones/mes | 1 millón de predicciones/mes |
| --- | ---: | ---: | ---: |
| Réplicas en demanda pico | 2 | 2 | 3 |
| Capacidad segura estimada (solicitudes/s) | 20 | 20 | 30 |
| Latencia p95 estimada | 231 ms | 238 ms | 310 ms |
| Costo mensual elástico (MXN) | $1,671 | $1,868 | $2,384 |
| Costo mensual fijo (MXN) | $2,163 | $2,359 | $2,752 |
| Costo por 1,000 predicciones (MXN) | $167.11 | $18.68 | $2.38 |
| Ahorro frente al esquema fijo | 22.7% | 20.8% | 13.4% |

En el escenario de un millón de predicciones mensuales, el diseño elástico proyecta un ahorro de **13.4%** frente al esquema fijo comparable, con un costo mensual de referencia de **$2,384 MXN**.

Las cifras son estimaciones obtenidas del modelo de costos y desempeño del anexo, con tarifas públicas consultadas el 29 de noviembre de 2026 y un tipo de cambio FIX de 19.6598 MXN/USD del 27 de noviembre de 2026. No son resultados de pruebas reales, facturas ni un costo total de propiedad bancario. Se excluyen impuestos, personal, integración, validación regulatoria y una eventual contratación Enterprise.

### Objetivos operativos propuestos (SLO)

| Indicador | Objetivo |
| --- | --- |
| Disponibilidad | ≥ 99.9% |
| Latencia p95 | ≤ 500 ms |
| Errores HTTP 5xx | < 1% |
| Uso sostenido de CPU | ≤ 60% |

Estos objetivos requieren validación experimental antes de su adopción. No representan un SLA contractual garantizado por Render Pro.

## 5. Gobernanza e inteligencia artificial responsable

La evaluación documental identifica como riesgo principal el uso de un modelo entrenado con información histórica de tarjetas de crédito de Taiwán (2005), sin calibración de probabilidades ni validación para México. Se plantea una auditoría integral que cubre:

- **Ética:** representatividad de los datos, sesgos geográficos y temporales, explicabilidad y supervisión humana.
- **Técnica:** seguridad de la API, consistencia de entradas, robustez, disponibilidad, trazabilidad y monitoreo.
- **Legal:** análisis de aplicabilidad de la legislación mexicana de protección de datos personales y normativa bancaria, así como revisión de proveedores y tratamiento de información.

El anexo desarrolla ejemplos simulados de paridad demográfica, igualdad de oportunidades, equalized odds y predictive parity. Las brechas ilustrativas no corresponden a resultados reales del modelo y no acreditan su equidad.

Se utilizan NIST AI RMF e ISO/IEC 42001:2023 como referencias de gobernanza, y el EU AI Act como referencia internacional de riesgo, sin afirmar certificación ni cumplimiento regulatorio.

## 6. Plan de escalamiento responsable

| Semanas | Etapa | Enfoque |
| --- | --- | --- |
| 1–2 | Diagnóstico | Inventario, riesgos y presupuesto |
| 3–5 | Rediseño | Arquitectura, seguridad y recuperación |
| 5–7 | FinOps | Capacidad, costos y objetivos de servicio |
| 7–9 | Validación | Fairness, calibración y revisión de uso |
| 10–11 | Piloto | Acceso limitado y datos sintéticos |
| 12 | Comité | Decisión de continuar, corregir o detener |

El plan propone un piloto con datos sintéticos, sujeto a autorizaciones y a un presupuesto de infraestructura de referencia de $2,400 MXN mensuales. El uso con clientes reales exige una nueva evaluación de negocio, validación local independiente y las autorizaciones aplicables.

## 7. Entregables del repositorio

| Archivo | Contenido |
| --- | --- |
| [01_Reporte_Tecnico.docx](01_Reporte_Tecnico.docx) | Reporte editable: análisis arquitectónico, FinOps, auditoría y plan de escalamiento. |
| [01_Reporte_Tecnico.pdf](01_Reporte_Tecnico.pdf) | Versión de consulta del reporte técnico. |
| [02_Anexo_Tecnico.xlsx](02_Anexo_Tecnico.xlsx) | Supuestos parametrizables, fórmulas, costos, desempeño, fairness y controles. |
| [02_Anexo_Tecnico.pdf](02_Anexo_Tecnico.pdf) | Versión de consulta del anexo técnico. |
| [03_Diagrama_Arquitectura.png](03_Diagrama_Arquitectura.png) | Comparación visual de las arquitecturas actual y propuesta. |
| [03_Diagrama_Arquitectura.pdf](03_Diagrama_Arquitectura.pdf) | Diagrama independiente en PDF. |

### Cómo consultar el proyecto

1. Abrir el reporte técnico para conocer el diagnóstico y la justificación de negocio.
2. Consultar el anexo en Excel para revisar los supuestos, fórmulas y escenarios de demanda.
3. Revisar el diagrama para identificar los componentes conservados y los controles propuestos.

Este repositorio contiene documentación y no requiere instalación de dependencias ni ejecución de código. El prototipo funcional se documenta en el repositorio de la Fase II.

## 8. Referencias principales

- Universidad Tecmilenio. Gestión de Proyectos de Inteligencia Artificial: Temas 21 y 22 y rúbrica de la Actividad 9.
- [Proyecto Fase II: Evaluación experimental de riesgo crediticio](https://github.com/miguelalejandreperez-rgb/riesgo-crediticio-fase-ll).
- [Render — Pricing](https://render.com/pricing) y [Scaling Render services](https://render.com/docs/scaling).
- [Banco de México — Tipo de cambio FIX](https://www.banxico.org.mx/apps/dao-web/4/52/Fix48.html).
- [FinOps Foundation — FinOps phases](https://www.finops.org/framework/phases/).
- [NIST — AI Risk Management Framework 1.0](https://doi.org/10.6028/NIST.AI.100-1).
- [ISO/IEC 42001:2023](https://www.iso.org/standard/42001).
- [Reglamento (UE) 2024/1689 — AI Act](https://eur-lex.europa.eu/eli/reg/2024/1689).
- [Ley Federal de Protección de Datos Personales en Posesión de los Particulares](https://www.diputados.gob.mx/LeyesBiblio/pdf/LFPDPPP.pdf).

Las referencias bibliográficas completas se encuentran en el reporte técnico.

## 9. Declaración de uso de IA

Se utilizó ChatGPT (OpenAI) como apoyo para el análisis documental, la elaboración de la propuesta, la redacción, los cálculos y los diagramas. La declaración de uso de IA se incluye en la carátula del reporte.

---

**Proyecto académico · Noviembre de 2026**

La documentación presenta una propuesta de evolución tecnológica y gobernanza; no constituye una autorización de operación bancaria ni una recomendación de crédito.
