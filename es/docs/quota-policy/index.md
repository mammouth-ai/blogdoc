# Sistema de cuotas y límites de uso

## ¿Cómo funcionan las cuotas?

Los límites de uso de Mammouth se definen **por sesión**. Las cuotas se renuevan por completo cada 3 horas.

Los distintos planes de suscripción (Starter, Standard y Expert) tienen asignaciones de uso diferentes.

---

## ¿Qué consume cuotas?

El consumo durante una sesión depende de varios factores:

| Factor | Descripción |
| --- | --- |
| **Longitud del mensaje** | Cuanto más largos sean tus mensajes, más consumirán. La longitud de las respuestas también cuenta. |
| **Tamaño del documento** | Los archivos e imágenes que añadas a la conversación afectan al consumo. |
| **Duración de la conversación** | Cuanto más larga sea una conversación, más costará cada intercambio (el contexto acumulado se vuelve a enviar con cada mensaje). |
| **Uso de herramientas** | Las herramientas, como la búsqueda web o la generación de documentos, consumen cuota adicional. |
| **Modelo elegido** | Los modelos más potentes consumen más cuota. |
| **Instrucciones de Mammouth** | Las instrucciones de Mammouth se incluyen en cada solicitud y afectan al consumo. |

---

## El principio de los límites por modelo

Mammouth está diseñado para que **no tengas que interrumpir tu trabajo**. Cuando alcanzas el límite de un modelo, Mammouth cambia automáticamente a un modelo más ligero para los siguientes intercambios. Recibirás una notificación cada vez que cambie el modelo, y el modelo que se está usando siempre estará visible en la conversación.

**Ejemplo:**

> Usas **Claude Opus** y alcanzas el límite → **Claude Sonnet** toma el relevo <br>
> Sigues usando el servicio y alcanzas el límite de **Claude Sonnet** → **Claude Haiku** toma el relevo
>

Así puedes seguir trabajando incluso cuando el uso es elevado.

---

## Elige el plan adecuado

Mammouth ofrece varios planes adaptados a distintos niveles de uso:

| Plan | Cuota | ¿Para quién? |
| --- | --- | --- |
| 🌱 **Starter** | Referencia | Uso diario general: el 80 % de los usuarios particulares prefiere este plan. |
| ⚡ **Standard** | 3 veces Starter | Usuarios intensivos que quieren más flexibilidad sin preocuparse por los límites de sesión: el 50 % de las empresas prefiere este plan. |
| 🚀 **Expert** | 10 veces Starter | Profesionales y usuarios avanzados con necesidades importantes y habituales. |

> 💡 La relación entre cantidad y precio mejora notablemente con los planes superiores: Expert ofrece 10 veces más cuota por solo 6 veces el precio de Starter.

---

## Límites relacionados con documentos

### Tamaño y volumen de entrada
- Contenido máximo de documentos por solicitud: 4 000 000 de caracteres (sumando todos los documentos procesados).

### Archivos compatibles
- Se admite una amplia gama de formatos de archivo (documentos, hojas de cálculo, presentaciones, código, imágenes, audio, vídeo, etc.).
[Consulta aquí la lista detallada](/es/docs/supported-file-extensions/).

### Límites de archivos por conversación
- Máximo de 50 archivos.
- Tamaño total máximo: 100 MB (entre todos los archivos).
- Tamaño máximo por PDF: 100 MB.
- Tamaño máximo por imagen: 30 MB.
- Tamaño máximo por archivo que no sea PDF (documentos, vídeo, audio): 20 MB.
- Un archivo comprimido (como `.zip` o `.tar`) puede contener hasta 50 archivos.

### Casos especiales
- Los PDF que solo contienen imágenes (por ejemplo, documentos escaneados que requieren OCR):
  - máximo de 50 páginas;
  - máximo de 20 MB.

> 💡 Para archivos grandes, comprímelos o divídelos antes de subirlos. Si un PDF supera los 100 MB, súbelo en formato `docx` o `txt`.

---

## Limitaciones de vídeo

### Formatos de vídeo disponibles

| Modelo | Relaciones de aspecto | Resoluciones | Duración |
| --- | --- | --- | --- |
| **Grok Imagine Video 1.5 Lite** | 16:9, 9:16, 1:1, 4:3, 3:4, 3:2, 2:3 | 480p, 720p, 1080p | 1–10 segundos |
| **Veo 3.1 Lite** | 16:9, 9:16 | 720p, 1080p | 4, 6 u 8 segundos |
| **Kling 2.5 Turbo Pro** | 16:9, 9:16, 1:1 | No ajustable | 5 o 10 segundos |

::: tip Estimación orientativa
A 720p, una cuota completa de 3 horas permite generar aproximadamente 8 segundos con Starter, 24 con Standard o 80 con Expert. El consumo real varía según el modelo y sus ajustes.
:::

---

## Consejos para optimizar tu consumo

### 🎯 Sé preciso y conciso

Formula instrucciones claras y detalladas desde el primer mensaje. Evita las peticiones vagas que requieren aclaraciones: cada mensaje adicional consume cuota.

### 💾 Usa Mammouths personalizados para conservar el contexto

Si necesitas usar un documento o una instrucción en varias conversaciones o durante una conversación larga, guárdalo en un **Mammouth personalizado**. Así no tendrás que volver a enviar la misma información cada vez.

👉 [Más información sobre Mammouths personalizados]( /es/docs/mammouth-assistant-tutorial/ )

### ✏️ Revisa el mensaje antes de enviarlo

Tómate un momento para comprobar que tu mensaje sea claro y completo. Un prompt bien redactado desde el principio reduce el número de mensajes necesarios y conserva tu cuota.

> 💡 Si alcanzas los límites con regularidad, considera los planes superiores de Mammouth para obtener cuotas más amplias.
