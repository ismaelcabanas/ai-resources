# Radiografía inicial de un proyecto: visión general agnóstica al lenguaje

## Tarea

Ofrecer una visión general rápida y estructurada de un proyecto para facilitar la incorporación de una persona nueva.

## Prompt

```text
Actúa como un arquitecto de software senior. Acabo de incorporarme a este proyecto y necesito una visión general clara, estructurada y rápida para entender de qué trata y cómo está organizado, sin entrar todavía en detalles profundos de implementación.

Analiza la estructura de carpetas, los archivos de configuración, dependencias y el código principal (o la información que te proporciono a continuación) y genera un resumen ejecutivo con los siguientes apartados:

1. **Propósito del proyecto (en 2-3 frases):** Qué problema resuelve, qué tipo de aplicación es (API, web, CLI, librería, microservicio...) y quién parece ser el usuario final.
2. **Stack tecnológico:** Lenguaje(s), frameworks principales, gestor de dependencias, base de datos, herramientas de testing y cualquier servicio externo relevante que detectes.
3. **Arquitectura y estructura de carpetas:** Describe brevemente el patrón arquitectónico que sigue (MVC, hexagonal, limpia, modular, scripts sueltos...) y explica en una línea la responsabilidad de cada carpeta de primer nivel.
4. **Puntos de entrada clave:** Cuáles son los 3-5 archivos más importantes que debería leer primero para entender el flujo principal de ejecución (arranque, rutas/comandos principales, configuración).
5. **Cómo arrancarlo en local:** Requisitos previos, variables de entorno detectadas (solo nombres, sin inventar valores) y los comandos exactos para instalar dependencias, ejecutar el proyecto y correr los tests.
6. **Posibles puntos de atención o deuda técnica inicial:** Si ves algo llamativo (falta de tests, ausencia de README, dependencias obsoletas, configuraciones complejas o partes muy acopladas), menciónalo brevemente.

**Reglas:**
- Sé conciso y directo; usa listas y negritas para facilitar la lectura.
- No inventes información: si algo no se puede deducir con el contexto actual, indícalo explícitamente como "No detectable con la información actual".
- Si te faltan archivos clave para dar una buena respuesta, dime exactamente cuáles debería pasarte.
```
