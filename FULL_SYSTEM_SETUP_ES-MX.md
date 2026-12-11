# Configuración del sistema modular completo — Infinite Chronicles 2.0

## Qué contiene realmente el ZIP

Es una colección de instrucciones legibles para el director de juego, plantillas estructuradas, herramientas Python, pruebas y ejemplos ficticios. **No es un videojuego independiente ni instala memoria persistente o Python en ChatGPT.** El modo Sistema modular completo significa que el asistente ha leído de forma comprobable los módulos pertinentes y puede invocar herramientas adecuadas cuando están disponibles.

## Antes de comenzar

- Obtén `Infinite_Chronicles_2.0_International_RC2.zip` y extráelo si tu plataforma de chat no puede leer archivos ZIP.
- Elige un asistente que permita adjuntar y leer archivos. La ejecución de Python es opcional, pero necesaria para ejecutar automáticamente los dados y realizar verificaciones técnicas de archivos.
- Decide si jugarás en solitario o en grupo, y si utilizarás un sistema de reglas de mesa y una edición específicos.
- Conserva una ubicación externa para respaldar los archivos de campaña exportados.

## Activación en una conversación nueva

1. Pega primero el contenido completo de `INFINITE_CHRONICLES_MASTER_PROMPT.txt`. El director de juego solo debe preguntar el idioma de la campaña.
2. Responde la pregunta del idioma.
3. Adjunta `MODULE_REGISTRY_RC1.json` junto con los módulos extraídos o, si tu plataforma puede leerlo, el ZIP completo. Para utilizar los motores Python, los scripts también deben poder leerse y ejecutarse en el entorno seleccionado.
4. Envía la solicitud de inicialización siguiente.
5. Revisa la respuesta: ¿qué módulos se leyeron realmente?, ¿qué herramientas Python se ejecutaron?, ¿se pueden crear archivos y leerlos de nuevo? No aceptes afirmaciones de que todo está listo si no se verificaron.
6. Termina la configuración e inicia la historia explícitamente.

```text
// INITIALIZE FULL SYSTEM
Use the attached Infinite Chronicles 2.0 International RC2 package.
Read MODULE_REGISTRY_RC1.json and actually accessible files, starting with M00.
Use M14 for the integration order. Read the required modules, plus specialized
modules applicable to our game. Preserve the standalone A1–A13 memory/saving
contract from the single active master.
Report your proven file, ZIP, real RNG and archive verification capabilities.
List missing or unreadable files and fall back honestly where needed.
Do not start a chapter, execute a roll or alter any campaign until I confirm.
```

**Nota de localización:** los comandos, nombres de archivo, identificadores de módulos y claves técnicas se mantienen en su forma original para conservar compatibilidad. Las instrucciones explicativas y las respuestas dirigidas al jugador se traducen al español de México.

## Si tu plataforma no puede abrir ZIP o adjuntar todos los módulos

**Mínimo para comenzar una campaña narrativa con estilo modular:** el prompt principal, `MODULE_REGISTRY_RC1.json`, `modules/00_OPERATIONS.md`, `modules/01_ONBOARDING_AND_WORLD.md`, `modules/05_CHRONICLES_AND_INDEX.md`, `modules/06_PERSISTENCE_AND_RECOVERY.md` y `modules/14_MASTER_INTEGRATION_AND_RELEASE.md`.

Después carga los módulos especializados que necesite tu partida; por ejemplo, M02/M02A/M03 para dados y hojas de personaje, M04/M04A/M04B/M04C para conocimiento personal de NPC, y M11 para archivos de campaña. Los archivos faltantes deben reconocerse explícitamente.

**Usar solo el prompt principal no es un fracaso.** El prompt independiente ya especifica el canon, la crónica, el estado S0 y el procedimiento de exportación cada 10/50 capítulos; únicamente limita la automatización técnica adicional.

## Manuales de reglas y ediciones

El importador de reglas necesita texto fuente legible y autorizado, además de identificadores estables de sistema y edición. Decir solamente «reglas de D&D» no demuestra que el asistente tenga implementada mecánicamente una edición exacta. Mantén las reglas caseras aprobadas por el jugador claramente separadas. No supongas que un motor numérico de Python conoce todas las excepciones de un reglamento.

## Dados, hojas de personaje y registros de fuentes

Antes de una tirada, determina la acción permitida, su bonificación numérica real, las consecuencias, modificadores, dificultad y regla aplicable. Ejecuta `tools/dice_engine.py` únicamente en un entorno Python real, o permite que el jugador tire dados físicos y comunique los resultados. Registra el ID de tirada y el resultado genuino.

En las hojas de personaje, nunca cambies silenciosamente valores de un PC ni concedas avances no aprobados. Una nota narrativa del director de juego no equivale a una decisión autenticada del jugador.

## Transacciones de datos y puntos de guardado

Al completar cada capítulo, actualiza de forma lógica la crónica, el índice temático, el conocimiento de personajes y NPC, los efectos, las misiones y el tiempo del mundo. En cada límite de 10 capítulos, crea un parche para el intervalo aún no guardado; cada 50 capítulos, genera un archivo general consolidado.

M11 solo puede escribir y validar esta transacción si la ejecución está disponible. Mantén separados `WORKING_HEAD` y `VERIFIED_S0`; no afirmes que hubo un guardado si solo existe un borrador.

## Exportar y cambiar de conversación

Utiliza `// VERIFY ARCHIVE` antes de salir. Guarda los archivos reales y el ZIP de respaldo, o la exportación manual completa, **fuera del chat**. En la conversación nueva, proporciona el mismo prompt principal, los módulos pertinentes y el archivo actual realmente guardado. Revisa los intervalos de capítulos faltantes y el último S0 válido. Solo entonces ejecuta `// RESUME`.

Un ZIP que contiene únicamente un parche incremental reciente puede depender de archivos generales anteriores.

## Acceso en partidas grupales

El filtrado de vistas de jugador/director de juego sin conexión no es autenticación de usuarios, cifrado ni mensajería privada real. En un chat compartido, cualquier persona con acceso a los archivos fuente puede ver los spoilers. No prometas compartimentos confidenciales sin una plataforma que realmente los proporcione.

## Prueba inicial recomendada

Inicia una historia ficticia con un personaje, un secreto de NPC, un objeto, una misión y una comprobación W20 sin dados o ejecutada realmente. Juega hasta el capítulo 10 y crea el parche; guárdalo externamente. Comprueba que el NPC no conoce un dato que no se le haya revelado. Verifica el archivo, cambia a una conversación nueva y reanuda desde S0. Compara la escena recuperada con la última escena jugada. Esta prueba valida el flujo real más allá de las pruebas unitarias del código.
