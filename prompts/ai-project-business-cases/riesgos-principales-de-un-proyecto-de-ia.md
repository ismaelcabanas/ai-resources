# Riesgos principales de un proyecto de IA

## Tarea

Entrevistar a la persona responsable de un proyecto de IA y transformar sus respuestas en su lista de riesgos principales: formato causa-evento-consecuencia, probabilidad e impacto con y sin controles, y KRIs vinculados a las métricas ya acordadas.

## Prompt

```text
Quiero que me ayudes a descubrir los principales riesgos de mi proyecto de IA conversando conmigo. Te lo cuento con mis palabras.
1) Hazme primero preguntas de UNA en UNA (máximo 5): qué datos usa, quién recibe el resultado, si asiste o decide solo, qué pasaría si se equivoca y quién lo usará.
2) Después propón los 5 o 6 riesgos principales con el formato «Debido a [CAUSA], puede ocurrir [EVENTO], lo que provocaría [CONSECUENCIA]». Revisa las 7 dimensiones, proyecto, adopción y los riesgos propios de la IA generativa.
3) Para cada riesgo: dimensión, probabilidad e impacto (1-5) sin controles, estrategia, control, responsable, plazo, P e I con el control y un KRI vinculado, si es posible, a una de mis métricas.
4) Cuando revise tu valoración, aplica mis correcciones antes de exportar. Señala lo que es hipótesis; no inventes hechos.
Mi proyecto y mis métricas: [relato-de-proyecto-y-metricas]
```

## Notas

- Sexto paso del flujo, con el patrón de entrevista de los [Indicadores clave](indicadores-clave-de-un-proyecto-de-ia.md): primero las preguntas (de una en una, máximo 5), después la propuesta. Toma como entrada el relato del proyecto y sus métricas (`[relato-de-proyecto-y-metricas]`).
- Las cinco preguntas anticipan las familias de riesgo: datos (privacidad, calidad), supervisión (asiste o decide solo), impacto del error y adopción.
- El KRI de cada riesgo se vincula, si es posible, a una de las métricas ya acordadas: así el cuadro de mando del flujo y el mapa de riesgos quedan conectados.
