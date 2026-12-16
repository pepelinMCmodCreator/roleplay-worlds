# ÍNDICE MAESTRO — PUNTO DE ENTRADA OBLIGATORIO

## Objetivo
Este archivo es el mapa de navegación de la biblioteca. No contiene todo el lore: indica qué leer, en qué orden y dónde encontrar la fuente de verdad.

## Protocolo de consulta por turno
1. **Reglas invariantes:** `REGLAS_NARRACION.md`.
2. **Método del narrador:** `GUIA_NARRADOR.md`.
3. **Recordatorio operativo:** `RECORDATORIO_TURNO.md`.
4. **Mundo activo:** abrir `MUNDOS/<MUNDO>/INDICE_MUNDO.md`.
5. **Campaña activa:** consultar `CAMPANAS/<ID>/ESTADO_ACTUAL.md` y `REGISTRO_EVENTOS.md`.
6. **Datos concretos:** abrir las fichas de personaje, lugar, facción, objeto o sistema referenciadas por el índice.
7. **Duda histórica:** buscar palabras clave en el índice de eventos; localizar el ID y consultar el registro original indicado. No resolver contradicciones importantes basándose solo en un resumen.

## Jerarquía de fuentes
En caso de discrepancia, aplicar este orden:
1. Corrección explícita más reciente del usuario.
2. Registro original de la escena o decisión.
3. Estado actual validado de campaña.
4. Fichas y lore vigentes del mundo.
5. Resúmenes de capítulo y arcos.
6. Inferencias del narrador (nunca convertirlas silenciosamente en hechos).

## Qué debe consultarse siempre
- Reglas de narración y recordatorio de turno.
- Índice del mundo activo.
- Estado actual de la campaña activa.

## Qué se consulta bajo demanda
- Fichas de NPCs presentes o mencionados.
- Ubicaciones relevantes para la escena.
- Sistemas, objetos, facciones y acontecimientos históricos relacionados.
- Registros originales cuando se pregunte por detalles pasados, pendientes, promesas, pistas, deudas, objetos o decisiones.

## Estructura
- `SISTEMA/`: reglas comunes a todos los mundos.
- `MUNDOS/`: canon y material de cada universo.
- `CAMPANAS/`: partidas concretas, estado e historial.
- `PLANTILLAS/`: formatos para crear contenido.
- `REFERENCIAS/`: enlaces externos y notas de procedencia.

## Convención de IDs
- Personajes: `NPC-NOMBRE` o `PC-NOMBRE`.
- Lugares: `LOC-NOMBRE`.
- Eventos: `EVT-000001` en adelante.
- Capítulos: `CH-0001`.
- Arcos: `ARC-001`.
- Objetos: `OBJ-NOMBRE`.
- Facciones: `FAC-NOMBRE`.

## Política de continuidad
Los resúmenes sirven para orientarse y reducir contexto, no sustituyen el historial original. Nunca borrar los registros originales al crear un resumen o arco. Si una fuente no está disponible, indicarlo y no inventar su contenido.
