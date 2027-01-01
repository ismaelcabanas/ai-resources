# Revisión sistemática de riesgos de un proyecto de IA

## Tarea

Analizar sistemáticamente los riesgos de un proyecto de IA: recorrer las 7 dimensiones más proyecto y adopción junto con los riesgos propios de la IA generativa y agentes, y devolver una tabla de riesgos con formato causa-evento-consecuencia y evidencia, señalando qué datos faltan.

## Prompt

```text
Actúa como analista de riesgos de IA. Analiza mi proyecto [DESCRIPCIÓN + datos + autonomía + usuarios] en las 7 dimensiones, más proyecto y adopción. Revisa los riesgos de IA generativa y agentes (alucinación, inyección, fuga de datos, permisos, sesgo, deriva, dependencia). Responde a las 6 preguntas de entrada. Devuelve una tabla: ID, riesgo (causa-evento-consecuencia), dimensión y evidencia. Indica qué datos te faltan.
```

## Notas

- Séptimo paso del flujo: complemento sistemático de [Riesgos principales de un proyecto de IA](riesgos-principales-de-un-proyecto-de-ia.md). Aquel descubre por entrevista las 5 o 6 principales; este recorre con método el marco completo (7 dimensiones, proyecto, adopción y riesgos de IA generativa y agentes). Ambos usan el formato causa-evento-consecuencia.
- El placeholder `[DESCRIPCIÓN + datos + autonomía + usuarios]` se alimenta directamente de la ficha del Kit (P1): descripción, datos, autonomía y usuarios.
- «Las 6 preguntas de entrada» no se enumeran en el prompt: conviene tenerlas definidas (o pedírselas al asistente) antes de usarlo.
