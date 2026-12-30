# Conectores (MCP)

Los conectores permiten que Mammouth interactúe con tus herramientas y servicios externos directamente desde el chat. Basados en el **Model Context Protocol (MCP)**, permiten que la IA lea y utilice tus datos en tiempo real, sin copiar y pegar.

---

## ✅ Conectores preconfigurados

Mammouth ofrece varios conectores preconfigurados que puedes activar con un solo clic desde [los ajustes de conectores](https://mammouth.ai/app/account/settings/connectors).

### Microsoft 365 {#microsoft-365}

Microsoft 365 permite a Mammouth buscar, leer y actuar sobre tus correos de Outlook, calendario, contactos y archivos de OneDrive, además de SharePoint y Teams con una cuenta profesional o educativa.

Al conectarlo, elige tu **Tipo de cuenta** antes de hacer clic en **Conectar**:

| Cuenta | Lo que Mammouth puede usar |
|---|---|
| **Cuenta profesional o educativa** | Correo de Outlook, calendario, contactos, OneDrive, SharePoint y Teams |
| **Cuenta personal** (Outlook.com, Hotmail, Live) | Correo de Outlook, calendario, contactos y OneDrive |

- **Aprobación de un administrador (cuentas profesionales o educativas):** un administrador de tu organización de Microsoft 365 debe aprobar Mammouth una vez para todos antes de que nadie pueda conectarse. En **Cuenta profesional o educativa**, haz clic en **Copiar enlace de aprobación** para enviárselo, o en **Abrir** si eres el administrador. Si Microsoft bloquea la conexión, Mammouth muestra **Se requiere aprobación del administrador** con el mismo enlace.
- **Las acciones que modifican tus datos** (enviar un correo, crear un evento, subir un archivo, publicar en Teams…) te piden aprobación cada vez por defecto. Puedes cambiarlo acción por acción en **Permisos de herramientas**, en los detalles del conector.
- **¿Te conectaste antes de que llegaran SharePoint, Teams y las acciones?** En los detalles del conector, desactiva **Activo en chats**, haz clic en **Desconectar** y vuelve a conectarlo (elige **Cuenta profesional o educativa** para SharePoint y Teams).
- **Las transcripciones de reuniones de Teams** solo están disponibles si un administrador de Teams ha activado la transcripción y la reunión se ha transcrito.

---

## 🛠️ Conectores MCP personalizados {#custom-mcp}

Para conectar una herramienta o un servicio que no esté disponible como conector preconfigurado, como [**Gmail**](./guides/google/) o **Google Drive**, o tus propios servicios, configura tu propio **servidor MCP personalizado**.

::: tip ¿Necesitas ayuda para conectar un servicio?
Pide ayuda a nuestro [Asistente MCP](https://mammouth.ai/app/assistants/join/b7e4fe25-aa1e-4fa3-9548-31ddabdad524), que te guiará paso a paso para configurar el conector.
:::

Para configurar un MCP personalizado:

1. Haz clic en **Añadir un conector** en la **página de conectores**: [mammouth.ai/app/account/settings/connectors](https://mammouth.ai/app/account/settings/connectors)
2. Introduce un **Nombre** y la **URL de MCP**, y haz clic en **Continuar**. Todavía no se ejecuta nada: Mammouth solo pregunta al servidor qué herramientas expone.
3. Si el servidor requiere autenticación, Mammouth elige la pantalla según su respuesta: una ventana de inicio de sesión para **OAuth**, un campo de **Clave de API** o un formulario de **Cliente OAuth** — consulta los detalles más abajo
4. En **Permisos de herramientas**, elige **Permitir siempre**, **Preguntar** o **Bloquear** para cada herramienta y haz clic en **Agregar MCP**. El conector estará disponible en tus conversaciones.

::: info Encontrar la URL (paso 2)
Consulta la documentación oficial de MCP de la herramienta o el servicio que quieres conectar. Por ejemplo, busca «MCP» junto con el nombre de la herramienta y copia la URL que aparece en su documentación. Normalmente se indica explícitamente, por ejemplo `https://mcp.stripe.com` o `https://mapstools.googleapis.com/mcp`.
:::

::: tip
Tu servidor debe ser accesible públicamente: se rechazan las direcciones locales (`localhost`, `127.0.0.1`) y las IP privadas. Para añadir un conector personalizado necesitas una suscripción activa. Consulta la [documentación de Model Context Protocol](https://modelcontextprotocol.io/) para obtener más información sobre cómo configurar tu propio servidor.
:::

### Requisitos del servidor

Mammouth solo utiliza el transporte **Streamable HTTP** y llama primero a `initialize` y después a `tools/list`.

Al añadirlo, Mammouth llama a `tools/list` una vez. Si el servidor responde, el conector estará listo.

Si el servidor responde con un error 401 o 403, el conector se crea y Mammouth busca primero OAuth; si no lo encuentra, te pide una clave API. Haz clic en **Más tarde** para completar la conexión en otro momento: el conector permanece en tu lista y sus detalles ofrecen **Conectar**.

### Conexión automática (recomendada)

La **conexión automática** es compatible con la mayoría de servidores OAuth y no requiere que configures nada. Tras **Continuar**, Mammouth detecta los puntos de conexión OAuth, se registra como cliente sobre la marcha y abre una ventana de inicio de sesión.

El servidor debe usar HTTPS, admitir el **registro dinámico de clientes** ([RFC 7591](https://datatracker.ietf.org/doc/html/rfc7591)) y permitir que el usuario vuelva a la URI de redirección que muestra Mammouth (`https://mammouth.ai/api/mcp/oauth/callback`).

Mammouth primero comprueba `/.well-known/oauth-protected-resource` en tu servidor MCP. Si el servidor de autorización está en otro dominio, publica este archivo: el campo `resource` debe contener la URL del servidor MCP y `authorization_servers` debe indicar ese dominio.

Si el archivo no está publicado o no especifica ningún servidor de autorización, Mammouth considera que el propio dominio del servidor MCP es el servidor de autorización y busca sus metadatos en `/.well-known/oauth-authorization-server` (y recurre a `/.well-known/openid-configuration` si el primer archivo no existe).

```json
{
  "issuer": "https://example.com",
  "authorization_endpoint": "https://example.com/oauth/authorize",
  "token_endpoint": "https://example.com/oauth/token",
  "registration_endpoint": "https://example.com/oauth/register",
  "response_types_supported": ["code"]
}
```

Si los metadatos que encuentra Mammouth no incluyen ningún `registration_endpoint`, muestra **Este MCP requiere configuración manual.** y te pide un ID de cliente y un secreto. Consulta **Conexión manual** más abajo. No es necesario empezar de nuevo.

Si la conexión automática falla, la ventana se cierra y se abren los detalles del conector. Haz clic en la flecha junto a **Volver a conectar** y elige **Usa una clave API** o **Usa tu propio cliente OAuth**.

### Clave API

Si tu servidor autentica las solicitudes con una clave estática, Mammouth te la pide tras **Continuar**: pégala en **Clave de API** y haz clic en **Guardar la clave**. Si tu servidor anuncia OAuth pero también acepta una clave, elige **Usa una clave API** en la flecha junto a **Volver a conectar**, en los detalles del conector. Mammouth la enviará al servidor en cada solicitud como token portador (`Authorization: Bearer <key>`). Un servidor al que se proporciona una clave API debe usar HTTPS.

Para sustituir la clave, desconecta el conector: sus detalles te pedirán una clave distinta.

### Conexión manual (ID de cliente y secreto)

La **conexión manual** es para servidores que no admiten el registro dinámico de clientes. Mammouth abre el formulario de cliente OAuth por sí solo cuando el servidor lo solicita. Si no, elige **Usa tu propio cliente OAuth** en la flecha junto a **Volver a conectar**, en los detalles del conector. Registra Mammouth en la consola de desarrollador del servidor con la **URI de redirección** que aparece en el formulario. Después, introduce el **ID de cliente** y, si el servidor lo requiere, el **Secreto de cliente** (déjalo vacío para un cliente público) y haz clic en **Continuar**.

Para cambiar más adelante el ID o el secreto de cliente, desconecta el conector (desactiva **Activo en chats** y luego **Desconectar**) y ve a **Administrar conexión** › **Cliente OAuth** › **Editar**. **Volver a conectar** reutiliza el cliente guardado. Si mantienes el mismo ID de cliente, deja el secreto vacío para conservar el guardado.

### Eliminar un conector personalizado

En los detalles del conector, desactiva **Activo en chats** en **Administrar conexión**. Un conector que no requiere inicio de sesión muestra entonces **Eliminar**: haz clic en él y, después, en **Confirmar eliminación**. Un conector en el que iniciaste sesión muestra en su lugar **Desconectar**: una vez desconectado, haz clic en **Eliminar conector en su lugar** debajo de su aviso y, después, en **Confirmar eliminación**.

### Si se rechaza la conexión

Al añadir el conector:

| Mensaje | Causa |
| --- | --- |
| This MCP URL is not allowed. | Dirección local, IP privada, credenciales en la URL o protocolo distinto de `http` / `https` |
| An MCP URL used with an API key must use HTTPS. | Has proporcionado una clave API, pero la URL del servidor usa `http` |
| This MCP took too long to respond. | Más de 10 segundos para aceptar la conexión o responder a `tools/list` |
| This MCP exposes N tools, the limit is 200. | Más de 200 herramientas |
| The schema of the tool "name" on this MCP is too large. | Un esquema de herramienta de más de 32 KB |
| This MCP has a tool name longer than 200 characters. | Un nombre de herramienta de más de 200 caracteres |
| Choose a different name for this MCP connector. | El nombre no contiene caracteres alfanuméricos o está reservado por un conector integrado |
| MCP connector name is already in use. | Ya tienes un conector con ese nombre |
| Paid access required. Check your subscription state in your Account settings. | Tu suscripción no está activa |
| Your team does not allow personal custom MCP connectors. | Tu equipo ha desactivado los conectores MCP personalizados personales |
| Too many custom MCP connection attempts. Please try again in a minute. | Más de cinco intentos de conexión en un minuto |
| Could not connect to this MCP. | El servidor no es accesible o ha respondido de forma inesperada |
| Could not connect to this MCP. Check the URL and try again. | Mensaje predeterminado para cualquier otro caso, por ejemplo, una URL sin esquema (`example.com/mcp`) |
| This MCP refused the API key. | Mammouth probó la clave con el servidor y este la rechazó |
| Could not save these credentials. | Se rechazó el ID o el secreto de cliente proporcionado |
| No OAuth endpoint was found at this address. If this server takes an API key or an OAuth client you registered on it, use that instead. | El servidor solicita autenticación, pero no publica metadatos OAuth: usa **Usa una clave API** o **Usa tu propio cliente OAuth** |

Al conectarte con OAuth, Mammouth abre una ventana hacia el servidor de autorización. Si no se cumplen los requisitos anteriores, el proceso no se completa y Mammouth muestra **Connection cancelled** cuando cierras la ventana. Comprueba los requisitos uno por uno.

---

## 💡 Ejemplos de uso

- **«Busca el último correo de Alice sobre el informe del tercer trimestre»** — El conector de Microsoft 365 busca en tu bandeja de entrada.
- **«Prepara una respuesta al último correo de Alice, sin enviarlo»** — El conector de Microsoft 365 crea el borrador, tras tu aprobación.
- **«Resume las incidencias abiertas en el repositorio frontend»** — El conector de GitHub obtiene los datos de las incidencias.
- **«¿Qué dice nuestra hoja de ruta del producto sobre la próxima versión?»** — El conector de Notion busca en tu espacio de trabajo.
- **«¿Cuál es el estado de la incidencia PROJ-1234?»** — El conector de Atlassian busca la incidencia de Jira.

---

## 📚 Guías de conexión

Guías paso a paso para conectar servicios específicos como [conectores MCP personalizados](#custom-mcp):

- **[Google: Gmail, Drive, Docs, Sheets, Slides, Calendar, Tasks y Chat](./guides/google/)**
- **[GitLab](./guides/gitlab/)**
- **[Canva](./guides/canva/)**
- **[Meta Ads](./guides/meta-ads/)**

Próximamente habrá más guías.

---

## ⚠️ Información útil

- Los conectores solo acceden a los datos cuando haces una pregunta explícita que lo requiere.
- Puedes desconectar un conector en cualquier momento desde los ajustes de tu cuenta.
- Para equipos: el **propietario principal** puede configurar e implementar conectores para todos los miembros del equipo desde la página **Permisos**. Consulta [Equipos y empresas](../teams/).
- Un conector de equipo se añade con **Agregar conector de equipo** en la página **Permisos**. Si su servidor usa una clave, haz clic en **Este MCP usa una clave de API** antes de **Continuar**: un conector de equipo solo acepta su clave al crearlo.

---

## ➡️ ¿Qué sigue?

👉 **[Primeros pasos con Mammouth](../introduction-to-mammouth/)**

👉 **[Cómo elegir el modelo de IA adecuado](../choosing-the-right-ai-model/)**
