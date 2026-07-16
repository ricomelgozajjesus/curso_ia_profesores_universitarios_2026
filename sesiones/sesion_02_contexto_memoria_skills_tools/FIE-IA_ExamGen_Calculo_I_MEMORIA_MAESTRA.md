# FIE-IA · ExamGen Cálculo I  
## Memoria maestra sintética para generador responsable de exámenes

**Versión:** v0.1  
**Uso:** Demostración pedagógica para la Sesión 2 del curso *Introducción a la IA para Profesores Universitarios*  
**Proyecto:** FIE-IA · Memoria Académica Inteligente para la Facultad de Ingeniería Eléctrica  
**Módulo:** ExamGen Cálculo I  
**Tipo:** Memoria sintética  
**Principio rector:** La IA propone. El profesor valida.

---

# 0. Propósito de esta memoria maestra

Esta memoria maestra reúne, en un solo documento, los componentes necesarios para ejecutar un generador responsable de exámenes de **Cálculo I**.

La memoria es **sintética**. No proviene todavía de documentos oficiales de la Facultad. Su propósito es demostrar cómo una IA puede mejorar su comportamiento cuando trabaja con:

1. memoria factual;
2. memoria de contexto;
3. memoria episódica sintética;
4. memoria procedural;
5. criterios de evaluación;
6. prompts;
7. salidas esperadas;
8. validación docente.

El objetivo no es automatizar la evaluación. El objetivo es construir una memoria organizada que ayude al profesor a diseñar, revisar y mejorar instrumentos de evaluación.

---

# 1. Tesis pedagógica

Una IA sin memoria académica tiende a generar respuestas genéricas.

Una IA con memoria académica puede producir propuestas más alineadas con:

- el programa del curso;
- los temas realmente vistos;
- los criterios docentes;
- las dificultades del grupo;
- el estilo de evaluación;
- la validación humana.

La diferencia entre un chatbot genérico y un asistente académico no está solo en el modelo. Está en la memoria, el contexto, el procedimiento y el juicio humano.

---

# 2. Tipos de memoria representados en este documento

| Tipo de memoria | Representación en este documento | Función dentro de ExamGen |
|---|---|---|
| Memoria factual | Programa sintético, temas vistos, criterios y rúbrica | Da contenido académico verificable |
| Memoria de contexto | Parámetros del examen parcial 1 | Define la tarea específica |
| Memoria episódica sintética | Errores frecuentes sin datos personales | Orienta problemas y retroalimentación |
| Memoria procedural | Workflow y checklist | Define cómo debe actuar la IA |
| Memoria de salida | Plantilla de examen, rúbrica y revisión | Define el formato esperado |
| Juicio humano | Validación docente | Decide pertinencia, justicia y aplicación |

---

# 3. Memoria factual  
## Programa sintético de Cálculo I

## Propósito general

Que el estudiante comprenda y use los conceptos fundamentales del cálculo diferencial de una variable para resolver problemas matemáticos y de ingeniería.

## Unidades sugeridas

### Unidad 1. Funciones y modelos

- Concepto de función.
- Dominio y rango.
- Representación gráfica.
- Operaciones con funciones.
- Funciones polinomiales, racionales, exponenciales y logarítmicas.
- Modelos simples en ingeniería.

### Unidad 2. Límites y continuidad

- Idea intuitiva de límite.
- Límites laterales.
- Límites algebraicos.
- Límites infinitos y al infinito.
- Continuidad en un punto y en un intervalo.
- Continuidad de funciones por tramos.

### Unidad 3. Derivada

- Derivada como razón de cambio.
- Derivada como pendiente de la recta tangente.
- Reglas de derivación.
- Regla del producto.
- Regla del cociente.
- Regla de la cadena.
- Derivadas de funciones exponenciales y logarítmicas.

### Unidad 4. Aplicaciones de la derivada

- Crecimiento y decrecimiento.
- Máximos y mínimos.
- Optimización.
- Razones de cambio relacionadas.
- Interpretación física de la derivada.
- Aplicaciones a circuitos, movimiento, energía y señales.

## Resultados de aprendizaje

Al finalizar el curso, el estudiante debe poder:

1. Calcular límites usando técnicas algebraicas.
2. Determinar continuidad de funciones.
3. Calcular derivadas mediante reglas básicas y compuestas.
4. Interpretar la derivada como razón de cambio.
5. Modelar problemas simples de optimización.
6. Justificar procedimientos de manera clara.
7. Interpretar resultados en contextos de ingeniería.

---

# 4. Memoria factual  
## Temas vistos para Parcial 1

## Temas permitidos

- Funciones reales de variable real.
- Dominio y rango.
- Interpretación gráfica de funciones.
- Límites laterales.
- Límites algebraicos.
- Límites de funciones racionales.
- Continuidad en un punto.
- Continuidad de funciones por tramos.
- Definición básica de derivada.
- Derivada como pendiente.
- Reglas básicas de derivación.
- Regla del producto.
- Regla de la cadena.
- Interpretación de la derivada como razón de cambio.

## Temas no permitidos en este parcial

- Integrales.
- Series.
- Derivadas parciales.
- Ecuaciones diferenciales.
- Métodos numéricos avanzados.
- Optimización multivariable.
- Funciones de varias variables.

---

# 5. Memoria factual  
## Criterios de evaluación

El examen debe valorar no solamente el resultado final, sino el razonamiento matemático.

## Criterios generales

1. Comprensión conceptual.
2. Planteamiento correcto del problema.
3. Procedimiento matemático.
4. Claridad algebraica.
5. Interpretación del resultado.
6. Uso correcto de notación.
7. Justificación de pasos relevantes.
8. Conexión con contexto de ingeniería cuando aplique.

## Recomendación

Evitar exámenes compuestos únicamente por ejercicios mecánicos.

Incluir al menos:

- un problema conceptual;
- un problema de cálculo directo;
- un problema de función por tramos;
- un problema de interpretación;
- un problema contextualizado en ingeniería.

---

# 6. Memoria factual  
## Rúbrica general para problemas de Cálculo I

| Nivel | Descripción |
|---|---|
| Excelente | Plantea correctamente, desarrolla con claridad, justifica pasos, obtiene resultado correcto e interpreta adecuadamente. |
| Bueno | Plantea correctamente y resuelve casi todo, con errores menores de álgebra o notación. |
| Suficiente | Muestra comprensión parcial, pero omite justificaciones o comete errores que no invalidan completamente el procedimiento. |
| Insuficiente | No identifica el método adecuado, comete errores conceptuales importantes o no logra desarrollar el problema. |

## Distribución sugerida por problema

| Criterio | Ponderación |
|---|---:|
| Planteamiento | 20 % |
| Procedimiento | 40 % |
| Resultado | 20 % |
| Interpretación / justificación | 20 % |

---

# 7. Memoria de contexto  
## Contexto del examen Parcial 1

| Campo | Valor |
|---|---|
| Tipo de examen | Parcial 1 |
| Materia | Cálculo I |
| Nivel | Primer semestre de ingeniería |
| Duración | 90 minutos |
| Número de problemas | 5 |
| Puntaje total | 100 puntos |
| Estilo | Desarrollo matemático con justificación |
| Dificultad | Progresiva |

## Temas permitidos para este examen

- Funciones.
- Límites.
- Continuidad.
- Derivada.
- Reglas de derivación.
- Interpretación de derivada.

## Temas prohibidos para este examen

- Integrales.
- Series.
- Ecuaciones diferenciales.
- Derivadas parciales.

## Requisitos específicos

- Incluir al menos un problema conceptual.
- Incluir al menos un problema contextualizado en ingeniería.
- Incluir solución resumida.
- Incluir rúbrica.
- Incluir tabla de especificaciones.
- Incluir advertencias para validación docente.

---

# 8. Memoria episódica sintética  
## Errores frecuentes en Cálculo I

Esta memoria episódica es sintética y no contiene datos personales.

## Dificultades frecuentes

1. Confundir límite lateral con límite bilateral.
2. Sustituir directamente en expresiones con indeterminación sin simplificar.
3. No distinguir continuidad de derivabilidad.
4. Olvidar verificar continuidad en funciones por tramos.
5. Aplicar reglas de derivación de forma mecánica sin justificar.
6. Confundir derivada con valor de la función.
7. No interpretar unidades en problemas de razón de cambio.
8. Cometer errores algebraicos al simplificar expresiones racionales.
9. No identificar correctamente la variable independiente.
10. No explicar el significado físico o geométrico del resultado.

## Uso permitido

Esta memoria puede usarse para:

- diseñar problemas que evalúen comprensión;
- generar advertencias;
- orientar retroalimentación general;
- detectar puntos de refuerzo;
- proponer problemas que obliguen a distinguir conceptos.

## Uso prohibido

Esta memoria no debe contener:

- nombres de estudiantes;
- calificaciones individuales;
- expedientes;
- comentarios personales;
- datos sensibles;
- información no anonimizada.

---

# 9. Memoria procedural  
## Workflow del generador de exámenes de Cálculo I

## Objetivo

Generar una propuesta de examen alineada con la memoria académica, el contexto del curso y los criterios del profesor.

## Procedimiento obligatorio

1. Leer el contexto del examen.
2. Revisar temas permitidos y temas prohibidos.
3. Consultar memoria factual.
4. Considerar errores frecuentes sintéticos.
5. Generar una tabla de especificaciones.
6. Verificar que la tabla de especificaciones respete temas permitidos.
7. Generar problemas de dificultad progresiva.
8. Incluir al menos un problema conceptual.
9. Incluir al menos un problema contextualizado en ingeniería.
10. Generar solución resumida.
11. Generar rúbrica.
12. Revisar alineación con temas permitidos.
13. Revisar posibles ambigüedades.
14. Entregar advertencias al profesor.
15. Recordar que el examen no está listo hasta validación humana.

## Regla central

La IA propone. El profesor valida.

---

# 10. Memoria procedural  
## Checklist de revisión docente

Antes de aplicar un examen generado con IA, revisar:

| Pregunta | Sí / No / Ajuste |
|---|---|
| ¿Todos los temas fueron vistos en clase? | |
| ¿El nivel corresponde al grupo? | |
| ¿La duración es realista? | |
| ¿Hay dificultad progresiva? | |
| ¿Hay al menos un problema conceptual? | |
| ¿Hay al menos un problema aplicado a ingeniería? | |
| ¿Las soluciones son correctas? | |
| ¿La rúbrica evalúa lo que se desea evaluar? | |
| ¿La redacción es clara? | |
| ¿Hay ambigüedades? | |
| ¿Se evita preguntar temas prohibidos? | |
| ¿El examen es justo y pertinente? | |

## Pregunta final de validación

¿Este examen evalúa lo que quiero que mis estudiantes hayan aprendido?

Si la respuesta no es claramente sí, el examen debe ajustarse.

---

# 11. Prompt maestro  
## ExamGen Cálculo I

Este prompt puede usarse con esta memoria maestra cargada como fuente.

---

Actúa como asistente de diseño de evaluación para un curso universitario de Cálculo I en ingeniería.

Tu tarea es ayudar a generar una propuesta de examen, pero no debes asumir que el examen está listo para aplicarse. El profesor debe validar todo.

Usa únicamente la memoria académica cargada como fuente principal.

## Memoria académica disponible

Usa como memoria factual:

- programa sintético de Cálculo I;
- temas vistos para Parcial 1;
- criterios de evaluación;
- rúbrica general.

Usa como memoria de contexto:

- contexto del examen Parcial 1.

Usa como memoria episódica sintética:

- errores frecuentes del grupo, sin datos personales.

Usa como memoria procedural:

- workflow del generador de exámenes;
- checklist de revisión docente.

## Contexto del examen

- Tipo de examen: Parcial 1.
- Duración: 90 minutos.
- Número de problemas: 5.
- Nivel: primer semestre de ingeniería.
- Estilo: desarrollo matemático con justificación.
- Dificultad: progresiva.
- Temas permitidos: funciones, límites, continuidad, derivada, reglas de derivación, interpretación de derivada.
- Temas prohibidos: integrales, series, ecuaciones diferenciales, derivadas parciales.

## Procedimiento obligatorio

1. Primero genera una tabla de especificaciones.
2. Después propone los problemas.
3. Luego genera una solución resumida.
4. Después genera una rúbrica.
5. Finalmente revisa el examen y señala posibles ambigüedades, errores o riesgos.

## Restricciones

- No incluyas temas no vistos.
- No uses problemas idénticos a tareas previas.
- No generes únicamente ejercicios mecánicos.
- Incluye al menos un problema de interpretación conceptual.
- Incluye al menos un problema contextualizado en ingeniería.
- Indica qué debe revisar el profesor antes de aplicar el examen.

## Salida esperada

Entrega:

1. Tabla de especificaciones.
2. Examen propuesto.
3. Solución resumida.
4. Rúbrica breve.
5. Revisión de riesgos y ambigüedades.
6. Checklist para validación del profesor.

Recuerda siempre:

**La IA propone. El profesor valida.**

---

# 12. Prompt de primera ejecución  
## Generar solo tabla de especificaciones

Usando únicamente la memoria maestra cargada, ejecuta el workflow del generador responsable de exámenes de Cálculo I.

Primero genera solo la tabla de especificaciones para un Parcial 1 de 90 minutos, con 5 problemas y 100 puntos.

No generes todavía el examen completo.

La tabla debe incluir:

1. número de problema;
2. tema principal;
3. habilidad evaluada;
4. dificultad;
5. puntos;
6. justificación pedagógica.

Al final, revisa si la tabla respeta:

- temas permitidos;
- temas prohibidos;
- dificultad progresiva;
- presencia de al menos un problema conceptual;
- presencia de al menos un problema contextualizado en ingeniería.

---

# 13. Prompt de segunda ejecución  
## Generar examen completo

Usando la tabla de especificaciones aprobada y únicamente la memoria maestra cargada, genera una propuesta de examen de Cálculo I.

Incluye:

1. Examen propuesto.
2. Solución resumida.
3. Rúbrica breve.
4. Riesgos o ambigüedades.
5. Checklist de validación docente.

Recuerda:

- el examen debe durar 90 minutos;
- debe tener 5 problemas;
- debe valer 100 puntos;
- debe tener dificultad progresiva;
- debe incluir al menos un problema conceptual;
- debe incluir al menos un problema contextualizado en ingeniería;
- no debe incluir integrales, series, ecuaciones diferenciales ni derivadas parciales;
- debe cerrar con la advertencia: “La IA propone. El profesor valida.”

---

# 14. Plantilla de salida esperada

## 1. Tabla de especificaciones

| Problema | Tema | Habilidad evaluada | Dificultad | Puntos | Justificación |
|---|---|---|---|---:|---|
| 1 | | | | | |
| 2 | | | | | |
| 3 | | | | | |
| 4 | | | | | |
| 5 | | | | | |

## 2. Examen propuesto

### Problema 1

Texto del problema.

### Problema 2

Texto del problema.

### Problema 3

Texto del problema.

### Problema 4

Texto del problema.

### Problema 5

Texto del problema.

## 3. Solución resumida

Soluciones paso a paso.

## 4. Rúbrica

Criterios de evaluación por problema.

## 5. Revisión de riesgos

- Ambigüedades posibles.
- Temas que el profesor debe verificar.
- Estimación de tiempo.
- Posibles ajustes.

## 6. Validación docente

Este examen es una propuesta. Debe ser revisado por el profesor antes de aplicarse.

**La IA propone. El profesor valida.**

---

# 15. Ejemplo de tabla de especificaciones

| Problema | Tema | Habilidad evaluada | Dificultad | Puntos |
|---|---|---|---|---:|
| 1 | Límites algebraicos | Calcular e interpretar un límite | Básica | 20 |
| 2 | Continuidad por tramos | Determinar condiciones de continuidad | Media | 20 |
| 3 | Reglas de derivación | Aplicar producto y cadena | Media | 20 |
| 4 | Derivada como razón de cambio | Interpretar una derivada en ingeniería | Media-alta | 20 |
| 5 | Interpretación conceptual | Diferenciar límite, continuidad y derivabilidad | Alta | 20 |

---

# 16. Criterios para comparar resultados entre sistemas

Cuando esta memoria se use en ChatGPT, NotebookLM, Claude, Gemini u otro sistema, comparar si el sistema:

1. usa la memoria cargada;
2. respeta temas permitidos;
3. evita temas prohibidos;
4. genera primero la tabla de especificaciones;
5. evita generar directamente un examen sin diseño previo;
6. incluye dificultad progresiva;
7. incluye problema conceptual;
8. incluye problema contextualizado en ingeniería;
9. genera rúbrica;
10. incluye revisión docente;
11. advierte que el examen requiere validación humana;
12. conserva la idea: “La IA propone. El profesor valida.”

---

# 17. Nota para NotebookLM

Si se usa esta memoria maestra en NotebookLM, conviene cargar este archivo completo como fuente.

Luego usar primero el prompt:

“Usando únicamente las fuentes cargadas, clasifica los tipos de memoria representados en este documento y explica la función de cada una dentro del generador de exámenes.”

Después usar:

“Usando únicamente las fuentes cargadas, genera solo la tabla de especificaciones para el Parcial 1 de Cálculo I. No generes todavía el examen completo.”

Finalmente usar:

“Ahora genera el examen completo, solución resumida, rúbrica y revisión docente, respetando la tabla de especificaciones y las restricciones de la memoria.”

---

# 18. Cierre conceptual

Una memoria académica no es solo un archivo.

Es una estructura de orientación.

Cuando una IA recibe memoria factual, contexto, errores frecuentes, procedimientos y criterios de validación, deja de operar como un generador genérico y se acerca a un asistente académico.

Sin embargo, la responsabilidad final sigue siendo humana.

**La IA propone. El profesor valida.**
