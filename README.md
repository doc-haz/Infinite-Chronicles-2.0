# Infinite Chronicles 2.0
### Framework portátil de RPG de mesa con IA para aventuras de larga duración

**Versión de referencia:** International RC2 (versión candidata)  
**Adaptación comunitaria:** doc-haz  
**Idiomas de esta adaptación:** Español de México (ES-MX) e inglés (EN)  
**Licencia:** MIT

[🇲🇽 Español (ES-MX)](#español-es-mx) · [🇺🇸 English](#english) · [Proyecto original](https://github.com/MrBrainPlay/Infinite-Chronicles-2.0)

> **Estado de esta adaptación:** trabajo en curso. Este fork conserva la referencia técnica del proyecto original. Los documentos en español se incorporarán y validarán progresivamente; no se debe asumir que los módulos o motores ya están traducidos.

---

# Español (ES-MX)

## ¿Qué es Infinite Chronicles 2.0?

Infinite Chronicles 2.0 es un framework de juego de rol de mesa asistido por inteligencia artificial, diseñado para campañas y aventuras de larga duración.

Busca resolver un problema común en las campañas extensas con IA: la pérdida de continuidad de personajes, promesas, lugares, decisiones y acontecimientos. Para ello, define una estructura explícita de memoria de campaña, crónicas por capítulo, conocimiento individual de personajes no jugadores (NPC), referencias a fuentes y archivos de guardado portátiles.

Ofrece dos modalidades:

- **Master Only:** utiliza un único prompt principal independiente. No requiere instalar Python para jugar en modalidad narrativa.
- **Sistema modular completo:** añade módulos especializados y herramientas Python opcionales para funciones como tiradas de dados, hojas de personaje, economía, misiones, tiempo del mundo e integridad de archivos.

## Características principales

- **Agencia del jugador:** el jugador conserva el control de las decisiones voluntarias de su personaje.
- **Continuidad de campaña:** canon, capítulos, índices, puntos de control y actualizaciones vinculadas a fuentes.
- **Conocimiento individual de NPC:** cada personaje conoce únicamente lo que ha presenciado, recibido o aprendido.
- **Reglas flexibles:** juego narrativo, híbrido o basado en reglas; el sistema y la edición deben verificarse.
- **Dados ejecutados de verdad cuando hay herramientas disponibles:** el motor Python utiliza una fuente aleatoria del sistema; una tirada narrada no se presenta como una ejecución real.
- **Mundo persistente:** misiones, promesas, consecuencias, viajes, dinero y progresión se registran como eventos diferenciados.
- **Campañas multilingües:** los textos narrativos y documentos nuevos pueden utilizar el idioma elegido, preservando los identificadores estables y las fuentes originales.
- **Guardados portátiles:** permite trasladar un archivo de campaña verificado a otra conversación.

## Cómo empezar

### Opción A — Master Only

1. Abre el archivo `INFINITE_CHRONICLES_MASTER_PROMPT.txt`.
2. Copia el contenido completo como primer mensaje de una conversación nueva con tu asistente de IA.
3. El director de juego debe preguntarte primero el idioma de la campaña.
4. Responde las preguntas de configuración: juego individual o grupal, ambientación, personaje, estilo y reglas opcionales.
5. Cuando estés listo, indica **«Iniciar capítulo 1»**.

El prompt principal contiene un protocolo de memoria a nivel de instrucciones: canon, crónica, índice temático, conocimiento individual de NPC, estado de personajes, misiones, promesas y puntos de recuperación. Incluye guardados cada 10 capítulos y consolidaciones cada 50.

**Importante:** un prompt no almacena datos de forma permanente por sí solo. Guarda los archivos o las exportaciones completas que genere la IA y vuelve a proporcionarlos al cambiar de conversación.

### Opción B — Sistema modular completo

1. Inicia con el prompt principal y selecciona el idioma de campaña.
2. Descarga el paquete completo desde **Releases → Assets** del proyecto original.
3. Adjunta el ZIP a la misma conversación si tu plataforma puede leerlo; de lo contrario, extráelo y proporciona el registro de módulos y los archivos pertinentes.
4. Solicita que el asistente lea realmente los archivos disponibles y compruebe si puede ejecutar Python, crear archivos, leerlos de nuevo y verificar los guardados.
5. Revisa las limitaciones reportadas antes de iniciar la partida.

Los scripts adjuntos no se ejecutan automáticamente. La disponibilidad de Python, acceso a archivos y generación de números aleatorios depende de la plataforma utilizada.

## Memoria y ciclo de guardado

| Momento | Acción |
|---|---|
| Cada capítulo | Actualizar el capítulo de trabajo y los hechos pertinentes |
| Capítulos 10, 20, 30, 40, etc. | Crear un parche de guardado o una exportación del nuevo intervalo |
| Capítulos 50, 100, 150, etc. | Consolidar canon, cronología, índices y cadena de archivos |
| En cualquier momento | `// STATUS`, `// SAVE`, `// CHECKPOINT`, `// VERIFY ARCHIVE`, `// RESUME` |

**Jugar no es lo mismo que guardar.** El sistema debe distinguir el último capítulo jugado del último archivo realmente creado y verificado. No existe un guardado automático en segundo plano por el simple hecho de utilizar el prompt.

## Archivos y documentación de esta adaptación

Este fork se está localizando progresivamente. La traducción ES-MX debe conservar nombres de archivos, identificadores, claves JSON, nombres de funciones, variables, rutas y sintaxis que sean necesarios para la compatibilidad.

- [Proyecto original y paquete completo RC2](https://github.com/MrBrainPlay/Infinite-Chronicles-2.0)
- [Versiones publicadas del proyecto original](https://github.com/MrBrainPlay/Infinite-Chronicles-2.0/releases)
- [Prompt principal](INFINITE_CHRONICLES_MASTER_PROMPT.txt)
- [Guía de usuario en inglés](USER_GUIDE_EN.md)
- [Inicio rápido en inglés](QUICKSTART_EN.md)
- [Configuración del sistema modular en inglés](FULL_SYSTEM_SETUP_EN.md)

Consulta la rama `i18n/es-mx` para el trabajo de localización en curso.

## Alcance y limitaciones

Infinite Chronicles es un proyecto comunitario independiente; no es un producto oficial de OpenAI ni de una editorial de juegos de rol. International RC2 es una versión candidata, no una garantía de continuidad perfecta en campañas extensas.

No todos los modelos o plataformas pueden leer ZIP, ejecutar Python, mantener archivos persistentes o proporcionar canales privados para partidas grupales. Los libros de reglas propietarios no se incluyen: utiliza únicamente materiales que tengas autorización para proporcionar y verifica el sistema y la edición correspondientes.

## Créditos y licencia

Este repositorio es un fork y una adaptación comunitaria del trabajo original de **MrBrainPlay**:

- Original: [MrBrainPlay/Infinite-Chronicles-2.0](https://github.com/MrBrainPlay/Infinite-Chronicles-2.0)
- Adaptación ES-MX: [doc-haz/Infinite-Chronicles-2.0](https://github.com/doc-haz/Infinite-Chronicles-2.0)

Se conserva la **Licencia MIT** del proyecto. Consulta [LICENSE](LICENSE) y conserva los avisos de copyright y permisos correspondientes. Los materiales de terceros, si los hubiera, mantienen sus respectivas licencias.

---

# English

## What is Infinite Chronicles 2.0?

Infinite Chronicles 2.0 is an AI-assisted tabletop role-playing framework designed for long-running campaigns and adventures.

It addresses a common challenge in extended AI campaigns: losing track of characters, promises, locations, decisions, and events. It uses an explicit campaign canon, chapter chronicles, individual NPC knowledge, source references, and portable save files.

It supports two play configurations:

- **Master Only:** a standalone master prompt. No Python installation is required for narrative play.
- **Full Modular System:** optional specialist modules and Python tools for dice, character sheets, economy, quests, world time, and archive integrity.

## Main features

- **Player agency:** players retain control over their characters' voluntary decisions.
- **Campaign continuity:** canon, chapters, indexes, checkpoints, and source-linked updates.
- **Individual NPC knowledge:** each character only knows what they have witnessed, received, or learned.
- **Flexible rules:** narrative, hybrid, or rules-based play; the exact system and edition must be verified.
- **Real dice execution when tools are available:** the Python engine uses a system random source; narrated results are never represented as actual execution.
- **Persistent world records:** quests, promises, consequences, travel, money, and progression are tracked as distinct events.
- **Multilingual campaigns:** new narrative and campaign documents can use the selected language while stable identifiers and original sources are preserved.
- **Portable saves:** verified campaign archives can be moved to another conversation.

## Getting started

### Option A — Master Only

1. Open `INFINITE_CHRONICLES_MASTER_PROMPT.txt`.
2. Copy the entire file into the first message of a new AI conversation.
3. The game master should ask for the campaign language first.
4. Answer the setup questions: solo or group, setting, character, play style, and optional rules.
5. Say **“Start Chapter 1.”**

The master prompt includes a prompt-level memory protocol for canon, chronicles, indexes, individual NPC knowledge, character state, quests, promises, and recovery checkpoints. It defines saves every 10 chapters and full consolidation every 50.

**Important:** a prompt cannot permanently store data by itself. Save the actual files or complete exports produced by the AI and provide them again when moving to a new conversation.

### Option B — Full Modular System

1. Start with the master prompt and choose the campaign language.
2. Download the complete package from **Releases → Assets** of the original project.
3. Upload the ZIP if your platform can actually read it; otherwise extract it and provide the module registry and relevant files.
4. Ask the assistant to read the available files and check Python execution, file creation, readback, and archive verification.
5. Review reported limitations before starting play.

Uploaded scripts do not execute automatically. Python, file access, and random-number generation depend on the selected platform.

## Memory and save cycle

| When | Action |
|---|---|
| Every chapter | Update the working chapter and relevant facts |
| Chapters 10, 20, 30, 40, etc. | Create a save patch or export for the new range |
| Chapters 50, 100, 150, etc. | Consolidate canon, chronology, indexes, and archive chain |
| Anytime | `// STATUS`, `// SAVE`, `// CHECKPOINT`, `// VERIFY ARCHIVE`, `// RESUME` |

**Played is not the same as saved.** The system must distinguish the latest played chapter from the latest archive that was actually created and verified. The prompt does not silently save anything in the background.

## Documentation in this adaptation

This fork is being localized progressively. The ES-MX translation must preserve filenames, identifiers, JSON keys, function names, variables, paths, and syntax required for compatibility.

- [Original project and complete RC2 package](https://github.com/MrBrainPlay/Infinite-Chronicles-2.0)
- [Original project releases](https://github.com/MrBrainPlay/Infinite-Chronicles-2.0/releases)
- [Master prompt](INFINITE_CHRONICLES_MASTER_PROMPT.txt)
- [English user guide](USER_GUIDE_EN.md)
- [English quick start](QUICKSTART_EN.md)
- [English full-system setup](FULL_SYSTEM_SETUP_EN.md)

See the `i18n/es-mx` branch for ongoing localization work.

## Scope and limitations

Infinite Chronicles is an independent community project, not an official OpenAI or tabletop publisher product. International RC2 is a release candidate, not a guarantee of flawless long-term continuity.

Not every model or platform can read ZIP files, execute Python, maintain persistent files, or provide private channels for group play. Proprietary rulebooks are not included. Only provide material you are authorized to use, and verify the relevant system and edition.

## Credits and license

This repository is a fork and community adaptation of the original work by **MrBrainPlay**:

- Original: [MrBrainPlay/Infinite-Chronicles-2.0](https://github.com/MrBrainPlay/Infinite-Chronicles-2.0)
- ES-MX adaptation: [doc-haz/Infinite-Chronicles-2.0](https://github.com/doc-haz/Infinite-Chronicles-2.0)

The original **MIT License** is retained. See [LICENSE](LICENSE) and preserve the applicable copyright and permission notices. Any third-party materials remain under their respective licenses.
