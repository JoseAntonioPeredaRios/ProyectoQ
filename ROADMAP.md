# Proyecto Q — Roadmap maestro

Documento vivo y fuente de verdad del estado de los proyectos. Versión inicial: 2026-12-28.

## Visión
Construir un instituto personal de matemáticas, investigación científica, finanzas cuantitativas, inteligencia artificial y tecnología capaz de producir conocimiento, software, modelos, datos y valor económico. Referencia metodológica: Jim Simons y Renaissance Technologies, sin asumir resultados replicables.

## Estado global
- Total: 40 proyectos.
- Resueltos por decisión del propietario: 4 (P01–P04; sin entregables verificados en este repositorio).
- Pendientes: 35.
- En curso: 1 (P05).
- En revisión / bloqueados / completados con entregable verificado: 0 registrados.
- Avance de cierre: 4/40 (10 %). No equivale a avance de implementación.

## Cómo actualizar este documento
Estados permitidos: Pendiente, En curso, En revisión, Bloqueado, Completado, Resuelto sin desarrollo. Editar la fila correspondiente, añadir enlace a evidencia o issue cuando exista, recalcular el resumen y registrar el cambio mediante commit. No marcar como completado sin pruebas y documentación; P01–P04 se cierran por decisión explícita del propietario; no se certifica su implementación. Los identificadores son permanentes. No hay sincronización automática con Issues.

## Fases y registro de proyectos

### Fase 0. Fundamentos matemáticos y computacionales

**Horizonte:** meses 1–2. **Conocimientos:** Aritmética, lógica, álgebra, ecuaciones, funciones, porcentajes y sucesiones; Python, Jupyter, Git, NumPy y Matplotlib.

**Entregable:** Entorno inicial de investigación.

| ID | Proyecto | Estado | Evidencia / próximo paso |
|---|---|---|---|
| P01 | Calculadora matemática en Python | ✅ Resuelto sin desarrollo | Decisión expresa del propietario: no implementar ni reabrir salvo instrucción expresa. |
| P02 | Motor de representación gráfica de funciones | ✅ Resuelto sin desarrollo | Cierre por decisión del propietario; sin evidencia de desarrollo verificada. |
| P03 | Simulador de interés compuesto | ✅ Resuelto sin desarrollo | Cierre por decisión del propietario; sin evidencia de desarrollo verificada. |
| P04 | Bitácora científica y repositorio de investigación | ✅ Resuelto sin desarrollo | Cierre por decisión del propietario; sin evidencia de desarrollo verificada. |

### Fase 1. Q-Math — Laboratorio matemático

**Horizonte:** meses 2–6 (continuo hasta 36). **Conocimientos:** Trigonometría, límites, derivadas, integrales, matrices, vectores, probabilidad y estadística.

**Entregable:** Biblioteca matemática con experimentos reproducibles.

| ID | Proyecto | Estado | Evidencia / próximo paso |
|---|---|---|---|
| P05 | Laboratorio de funciones matemáticas | 🔵 En curso | El propietario dio por completado el [experimento de traslaciones](q-math/p05/01-traslaciones.ipynb). Sigue registrar y contrastar las predicciones en el [experimento de secantes y derivada](q-math/p05/02-secantes-y-derivada.ipynb), como preparación para P06. |
| P06 | Motor de cálculo diferencial | ⬜ Pendiente | — |
| P07 | Motor de integración numérica | ⬜ Pendiente | — |
| P08 | Laboratorio de álgebra lineal | ⬜ Pendiente | — |
| P09 | Simulador de probabilidad y estadística | ⬜ Pendiente | — |
| P10 | Laboratorio de sistemas dinámicos y caos | ⬜ Pendiente | — |

### Fase 2. Q-Observatory — Observatorio financiero

**Horizonte:** meses 3–7. **Conocimientos:** Instrumentos financieros, rendimientos, volatilidad, correlación, macroeconomía y series temporales; Pandas, SQL, APIs.

**Entregable:** Plataforma de análisis de mercados internacionales y peruanos.

| ID | Proyecto | Estado | Evidencia / próximo paso |
|---|---|---|---|
| P11 | Recolector automatizado de datos financieros | ⬜ Pendiente | — |
| P12 | Base de datos histórica de activos | ⬜ Pendiente | — |
| P13 | Dashboard financiero | ⬜ Pendiente | — |
| P14 | Observatorio macroeconómico | ⬜ Pendiente | — |
| P15 | Mapa de relaciones entre activos | ⬜ Pendiente | — |

### Fase 3. Q-Research — Investigación cuantitativa

**Horizonte:** meses 6–12. **Conocimientos:** Inferencia, regresión, optimización, econometría, estacionariedad y series temporales.

**Entregable:** Motor para formular, evaluar y documentar hipótesis.

| ID | Proyecto | Estado | Evidencia / próximo paso |
|---|---|---|---|
| P16 | Motor de análisis estadístico | ⬜ Pendiente | — |
| P17 | Detector de anomalías financieras | ⬜ Pendiente | — |
| P18 | Investigador de momentum | ⬜ Pendiente | — |
| P19 | Investigador de reversión a la media | ⬜ Pendiente | — |
| P20 | Motor de cointegración y arbitraje estadístico | ⬜ Pendiente | — |

### Fase 4. Q-Backtest — Simulación

**Horizonte:** meses 8–14. **Conocimientos:** Procesos estocásticos, métodos numéricos, probabilidad avanzada e intervalos de confianza.

**Entregable:** Infraestructura de simulación con capital ficticio, costes y distintos regímenes.

| ID | Proyecto | Estado | Evidencia / próximo paso |
|---|---|---|---|
| P21 | Motor de backtesting | ⬜ Pendiente | — |
| P22 | Simulador de Monte Carlo | ⬜ Pendiente | — |
| P23 | Simulador de ejecución de órdenes | ⬜ Pendiente | — |
| P24 | Motor de validación y robustez | ⬜ Pendiente | — |

### Fase 5. Q-Capital — Ingeniería de capital

**Horizonte:** meses 10–18. **Conocimientos:** Optimización convexa, covarianza, Lagrange, teoría de carteras y utilidad esperada.

**Entregable:** Administración simulada de capital con límites de riesgo.

| ID | Proyecto | Estado | Evidencia / próximo paso |
|---|---|---|---|
| P25 | Motor de optimización de carteras | ⬜ Pendiente | — |
| P26 | Sistema de gestión de riesgos | ⬜ Pendiente | — |
| P27 | Motor de asignación dinámica de capital | ⬜ Pendiente | — |
| P28 | Sistema de inversión simulada | ⬜ Pendiente | — |

### Fase 6. Q-AI — Inteligencia artificial

**Horizonte:** meses 12–24. **Conocimientos:** Cálculo multivariable, optimización, teoría de la información, inferencia bayesiana y aprendizaje estadístico.

**Entregable:** Plataforma de descubrimiento y comparación de modelos con supervisión humana.

| ID | Proyecto | Estado | Evidencia / próximo paso |
|---|---|---|---|
| P29 | Motor de aprendizaje automático financiero | ⬜ Pendiente | — |
| P30 | Laboratorio de redes neuronales | ⬜ Pendiente | — |
| P31 | Motor de inferencia bayesiana | ⬜ Pendiente | — |
| P32 | Sistema de algoritmos evolutivos | ⬜ Pendiente | — |
| P33 | Motor de regresión simbólica | ⬜ Pendiente | — |
| P34 | Agente investigador autónomo | ⬜ Pendiente | — |

### Fase 7. Q-Ventures — Monetización tecnológica

**Horizonte:** meses 4–36 y continuo. **Conocimientos:** Demanda, competencia, costes, viabilidad y desarrollo de productos.

**Entregable:** Validación de servicios, software y modelos de ingresos.

| ID | Proyecto | Estado | Evidencia / próximo paso |
|---|---|---|---|
| P35 | Plataforma de análisis financiero | ⬜ Pendiente | — |
| P36 | Servicio de automatización y análisis de datos | ⬜ Pendiente | — |
| P37 | Producto financiero por suscripción | ⬜ Pendiente | — |
| P38 | Laboratorio de oportunidades empresariales | ⬜ Pendiente | — |

### Fase 8. Q-Institute — Instituto de investigación

**Horizonte:** meses 18–36 y continuo. **Conocimientos:** Matemáticas aplicadas, sistemas complejos, IA, economía computacional e investigación científica.

**Entregable:** Plataforma integrada y líneas de investigación propias.

| ID | Proyecto | Estado | Evidencia / próximo paso |
|---|---|---|---|
| P39 | Plataforma integrada Q-System | ⬜ Pendiente | — |
| P40 | Programa de investigación matemática y científica | ⬜ Pendiente | — |

## Cronograma maestro
Los plazos son orientativos, contados desde el inicio efectivo; las fases se superponen. No se ha realizado diagnóstico de nivel ni disponibilidad.
| Hito | Resultado esperado |
|---|---|
| Mes 1 | Primeros programas matemáticos |
| Mes 3 | Laboratorio matemático inicial |
| Mes 6 | Observatorio financiero funcional |
| Mes 12 | Motor de investigación y primeras estrategias evaluadas |
| Mes 18 | Gestión de riesgos simulada |
| Mes 24 | Integración de IA |
| Mes 36 | Plataforma integrada e investigación propia |

## Arquitectura Q-System
```mermaid
flowchart TD
    M[Q-Math] --> R[Q-Research]
    O[Q-Observatory] --> R
    R --> B[Q-Backtest]
    R --> A[Q-AI]
    A --> R
    B --> C[Q-Capital]
    C --> V[Q-Ventures]
    C --> I[Q-Institute]
    I --> R
```
Los módulos deben ser comprensibles, probados, documentados y reutilizables. Usar principalmente Python, NumPy, Pandas, SciPy, SymPy, Matplotlib, Statsmodels, Scikit-learn, Jupyter, SQL y Git.

## Distribución inicial del tiempo
| Área | Proporción | Ejemplo: 25 h/semana |
|---|---:|---:|
| Matemáticas | 40 % | 10 h |
| Programación y construcción | 25 % | 6,25 h |
| Finanzas cuantitativas | 15 % | 3,75 h |
| Investigación científica | 10 % | 2,5 h |
| Desarrollo empresarial | 10 % | 2,5 h |

## Proyecto inaugural: laboratorio de crecimiento del capital
Integra P02 y P03 sin desarrollar P01. Pregunta: ¿cómo evoluciona el capital con el tiempo, rentabilidad, aportaciones e incertidumbre?
Modelo inicial: C(t) = C₀(1+r)^t. Tasa constante hipotética, sin aportaciones, impuestos ni comisiones; no es una predicción.
Extender a sucesiones, series geométricas, exponenciales, logaritmos, límites, derivadas, optimización, inflación, rentabilidad real, probabilidad, procesos estocásticos y Monte Carlo.

## Primeros 30 días
- Semana 1: configurar Python, Jupyter y Git; diagnóstico matemático; variables, expresiones y funciones; iniciar representación gráfica (se sustituye la calculadora P01).
- Semana 2: sucesiones y progresiones; deducir interés compuesto; implementar el modelo; graficar crecimiento.
- Semana 3: aportaciones periódicas; tasas nominales y reales; comparar escenarios; documentar hipótesis y resultados.
- Semana 4: interfaz del simulador; pruebas; informe científico; publicar versión 0.1.

## Experimentos y modelos de referencia
- Q-Math: derivadas y pendientes, distribuciones, transformaciones lineales y bifurcaciones.
- Q-Observatory: normalizar y comparar acciones, bonos, divisas y materias primas; observar inflación, PBI y tasas.
- Q-Research: investigar reversión a la media mediante z = (x − μ)/σ, estimado con información disponible en el momento. Una desviación no garantiza reversión.
- Q-Backtest: Monte Carlo con capital inicial ficticio de S/ 10 000, tasas y volatilidades hipotéticas; movimiento browniano geométrico como referencia simplificada.
- Q-Capital: minimizar wᵀΣw sujeto a wᵀμ = r* y suma de pesos igual a 1; estudiar sensibilidad a estimaciones y restricciones.
- Q-AI: equilibrar error predictivo y complejidad mediante pérdida regularizada; comparar contra modelos simples.
Los gráficos y simulaciones de la conversación original son ilustrativos, no resultados empíricos; aquí se conservan sus objetivos, no sus controles interactivos.

## Monetización en paralelo
| Oportunidad | Complejidad inicial | Modelo de ingresos |
|---|---|---|
| Automatización empresarial | Baja | Por proyecto |
| Análisis de datos | Baja-media | Servicios |
| Dashboards financieros | Media | Venta o suscripción |
| Simuladores financieros | Media | Licencias |
| Software cuantitativo | Alta | Suscripción |
| Investigación especializada | Alta | Consultoría |
| Gestión de capital propio | Muy alta | Rendimientos inciertos |
Priorizar habilidades y herramientas comercializables antes de depender de retornos financieros. Investigar Perú, Latinoamérica y mercados internacionales; validar demanda antes de invertir.

## Metodología y criterio de cierre
Problema → Matemáticas → Hipótesis → Modelo → Algoritmo → Código → Experimento → Evaluación → Mejora → Aplicación económica.
Cada proyecto deberá registrar objetivo, prerrequisitos, hipótesis, variables, supuestos, datos, modelo, código, pruebas, métricas, resultados, limitaciones y conclusiones, según corresponda. Documentar también los experimentos fallidos.
Prevenir sobreajuste, sesgo de supervivencia, anticipación, fuga de información, pruebas múltiples, patrones espurios y cambios de régimen. Considerar comisiones, impuestos, liquidez, deslizamiento e impacto de mercado; validación temporal, fuera de muestra y sensibilidad. Comenzar con datos históricos y capital ficticio; cualquier uso real exige evaluación rigurosa y cumplimiento normativo.
Medir éxito por comprensión y demostración matemática, resolución de problemas, sistemas funcionales, investigación reproducible, modelos originales y valor económico.

## Registro de decisiones
| Fecha | Decisión |
|---|---|
| 2026-12-28 | Se establece el roadmap de 40 proyectos; P01 se declara resuelto sin desarrollo por orden del propietario. Los demás quedan pendientes hasta confirmar su situación. |
| 2026-12-28 | Por instrucción del propietario se cierran P02–P04 como resueltos, sin certificar entregables; P05 pasa a ser el siguiente recomendado. |
