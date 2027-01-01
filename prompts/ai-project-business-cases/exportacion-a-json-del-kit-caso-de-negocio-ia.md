# Exportación a JSON del Kit Caso de Negocio IA

## Tarea

Exportar a JSON, con estructura fija y sin comentarios, el caso de negocio y las métricas acordados en el flujo: el resultado es el fichero de datos del Kit Caso de Negocio IA, descargable y listo para usar fuera del chat.

## Prompt

```text
Convierte lo que hemos acordado en este chat en JSON para el Kit Caso de Negocio IA: tus métricas y la ficha de tu caso.
Devuelve SOLO el JSON, sin comentarios, con la estructura exacta:
{"tipo":"caso","proyecto","descripcion","relato","ficha":{problema, usuarios, como_ayuda_ia, datos, herramienta, autonomia, fase, sponsor, valor_esperado, costes, supuestos},"estrella_polar","metricas":[{id, familia, nombre, …, linea_base, objetivo, umbral_rojo, decision, dato, valores}]}
Rellena la ficha con lo hablado en el chat (también P1); lo que no sepas, "". Números con punto decimal; sin línea base, null. No inventes datos. Devuelve un fichero json que pueda descargar.
```

## Notas

- Quinto paso del flujo: recoge lo acordado en los pasos anteriores (P1–P4) — dice «lo que hemos acordado en este chat» y «(también P1)» —, así que necesita en el mismo chat la ficha, los indicadores, el test del diablo y el árbol, o sus resultados pegados.
- En la estructura de `metricas`, el «…» abrevia los campos de la ficha de cada métrica del [Árbol de métricas](arbol-de-metricas-de-un-proyecto-de-ia.md): fórmula, adelantada o retrasada, unidad, fuente, frecuencia y responsable.
- Disciplina de datos heredada del flujo: lo que no se sabe va como "" en la ficha y como null en la línea base; nunca se inventa.
