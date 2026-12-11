# Inicio rápido — Infinite Chronicles 2.0

**International RC2 · No se requiere programación para Master Only**

## A. Comenzar con un solo prompt principal

1. Descomprime el paquete de la versión o descarga el archivo TXT independiente del prompt principal.
2. Copia el contenido completo de `INFINITE_CHRONICLES_MASTER_PROMPT.txt` en una **conversación nueva con tu IA**. Envíalo como primer mensaje.
3. El director de juego debe preguntarte **únicamente el idioma de la campaña**. Puedes elegir español, inglés u otro idioma compatible con la plataforma.
4. Responde las preguntas breves de configuración: juego individual o grupal; género y ambientación; modalidad narrativa, híbrida o de mesa; personaje; edición de reglas, si aplica; estilo y límites de contenido.
5. Cuando estés listo, indica **«Iniciar capítulo 1»**. Tú decides las acciones de tu personaje (PC); el director de juego narra los NPC y las consecuencias.
6. Al terminar el capítulo 10, solicita el parche de guardado de los capítulos 1–10. Repite en los capítulos 20, 30 y 40. El capítulo 50 requiere una consolidación general, un archivo versionado y el estado S0 exacto.
7. Utiliza `// STATUS` para distinguir el **último capítulo completado** del **último capítulo guardado y verificable**. Si la IA solo entrega texto, guarda tú mismo la exportación fuera del chat.

## B. Activar los módulos avanzados

Sigue los pasos de A hasta elegir el idioma. Después adjunta el ZIP **solo si tu plataforma realmente puede leerlo**, o sube los archivos de módulos extraídos junto con el registro. Pide al asistente que lea y verifique los archivos, no que se limite a reconocer sus nombres.

Envía:

```text
// INITIALIZE FULL SYSTEM
Read MODULE_REGISTRY_RC1.json and the modules actually available in this chat.
Apply M00 first, M14 for integration, and the required/specialized modules relevant to our game.
Check actual Python execution and file read/write/verification capabilities.
Report any unreadable or missing files. Do not start a scene yet.
```

Para utilizar mecánicas de mesa, el director debe verificar el perfil de reglas y la edición antes de aplicar reglas específicas. Usa dados ejecutados realmente o tus propios dados físicos. Adjuntar scripts `.py` **no significa que la IA los haya ejecutado**.

## Guardar y reanudar

```text
// STATUS
// SAVE
// VERIFY ARCHIVE
// EXPORT CAMPAIGN
// RESUME
```

Al cambiar de conversación, inicia un chat nuevo y proporciona el mismo prompt principal junto con el último archivo de campaña realmente guardado o la exportación completa. Para el sistema modular, proporciona también el registro y los módulos necesarios. Primero verifica la cobertura de capítulos y el estado S0; después utiliza `// RESUME`.

Sin archivos de los capítulos que no se guardaron, no es posible recuperarlos de forma confiable.

## Ayuda

Consulta la [guía de usuario ES-MX](USER_GUIDE_ES-MX.md), la [configuración completa ES-MX](FULL_SYSTEM_SETUP_ES-MX.md) y los documentos originales en inglés mientras termina la localización.
