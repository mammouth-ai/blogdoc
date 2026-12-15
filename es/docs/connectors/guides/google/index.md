# Conectar los servicios de Google a Mammouth

La misma configuración sirve para Gmail, Drive, Calendar, Docs, Sheets, Slides, Chat y Tasks. Los pasos usan Gmail como ejemplo. La tabla al final de esta página indica la URL del servidor y las API que hay que habilitar para cada servicio.

## 1. Añadir el conector

- Abre los **ajustes de conectores** en Mammouth.
- Haz clic en **Agregar un servidor MCP personalizado**.
- Introduce **Gmail** como nombre y `https://gmailmcp.googleapis.com/mcp/v1` como URL del servidor, y haz clic en **Continuar**.
- Mammouth muestra **Este servidor requiere configuración manual.** y abre el formulario de cliente OAuth. Déjalo abierto.

## 2. Configurar Google Cloud

Elige una de dos configuraciones:

- **Modo personal**: la más rápida. Google no la desconecta a los 7 días ni muestra ninguna pantalla de advertencia, pero solo la cuenta de Google que la crea puede conectarse.
- **Proyecto estándar**: necesario si otras personas, como tu equipo, se conectan con su propia cuenta de Google.

### Modo personal

- Inicia sesión en Google con la cuenta que vas a conectar a Mammouth y abre la [página de configuración del modo personal](https://console.cloud.google.com/auth/overview/personal).
- Introduce un nombre de aplicación, por ejemplo, *Mammouth*, y elige **Aplicación web**.
- Añade este URI de redirección autorizado:  
  `https://mammouth.ai/api/mcp/oauth/callback`
- Marca **Usar este cliente para un agente potenciado por IA** (necesario para Gmail MCP).
- Crea el cliente y copia su **ID de cliente** y **secreto de cliente**. Google muestra el secreto completo una sola vez.
- En el proyecto creado por Google, abre **APIs y servicios** y habilita **Gmail API** y **Gmail MCP API** (`gmailmcp.googleapis.com`).
- Pasa directamente a la sección 5.

::: info
Cualquier otra cuenta de Google recibe un error `client_user_mismatch` con este cliente. En esa página, selecciona un proyecto que ya esté en modo personal o crea uno nuevo. Un proyecto que no esté en modo personal no puede pasar a él. Con una cuenta de Google Workspace, puede que tu administrador aún tenga que permitir el acceso a Gmail.
:::

### Proyecto estándar

- Abre la [consola de Google Cloud](https://console.cloud.google.com/) y crea un proyecto nuevo para Mammouth. Después, selecciónalo en el selector de proyectos de la parte superior de la consola. Evita reutilizar un proyecto existente: publicarlo en la sección 3 afecta a todos sus clientes OAuth.
- En **APIs y servicios**, habilita **Gmail API** y **Gmail MCP API** (`gmailmcp.googleapis.com`).

## 3. Configurar la pantalla de consentimiento

- Abre **Google Auth Platform** y haz clic en **Comenzar** (si el proyecto ya tiene una pantalla de consentimiento, revisa estos valores en **Branding** y **Público**):
  - **Información de la aplicación**: introduce un nombre de aplicación, por ejemplo *Mammouth*, y tu correo de asistencia.
  - **Público**: elige **Externo**.
  - **Información de contacto**: introduce tu correo.
  - **Finalizar**: acepta la política y haz clic en **Crear**.
- Abre **Desarrollo de la marca** (Branding) y completa:
  - **Página principal de la aplicación** y **Vínculo a la Política de Privacidad de la aplicación**. Si no tienes sitio web, usa `https://mammouth.ai` y `https://info.mammouth.ai/docs/privacy-policy/`. Sirven mientras no solicites la verificación de Google, que exige un dominio de tu propiedad.
  - **Dominios autorizados**: añade el dominio de esos vínculos, por ejemplo `mammouth.ai`.
  - Deja vacío el **Logotipo de la aplicación**: un logotipo obliga a Google a verificar tu aplicación.
  - Haz clic en **Guardar**.
- Abre **Público**, haz clic en **Publicar aplicación** y después en **Confirmar**. El estado de publicación pasa a **En producción**. No hace falta la verificación de Google: hasta 100 usuarios pueden conectarse, aceptando cada uno una pantalla de advertencia (ver la sección 5).

::: warning
Mientras la aplicación esté en **Prueba**, Google desconecta Mammouth a los 7 días. Publícala para seguir conectado.
:::

::: tip
Con una cuenta de Google Workspace usada solo dentro de tu organización, y un proyecto que pertenezca a esa organización, elige **Interno** en **Público**: sin verificación, sin pantalla de advertencia y sin publicación.
:::

## 4. Crear credenciales OAuth

- Ve a **APIs y servicios → Credenciales → Crear credenciales → ID de cliente de OAuth**.
- Elige **Aplicación web** y asígnale un nombre, por ejemplo, *Mammouth Gmail*.
- Añade este URI de redirección autorizado:  
  `https://mammouth.ai/api/mcp/oauth/callback`
- Marca **Usar este cliente para un agente potenciado por IA** (necesario para Gmail MCP).
- Crea el cliente y copia su **ID de cliente** y **secreto de cliente**.

## 5. Conectar en Mammouth

- Vuelve al formulario de cliente OAuth e introduce el ID de cliente y el secreto de cliente.
- Haz clic en **Continuar** y autoriza Gmail en la ventana de Google.
- Con un proyecto estándar en **Externo**, Google muestra **Google no ha verificado esta aplicación**: haz clic en **Configuración avanzada** y después en **Ir a [nombre de tu aplicación] (no seguro)**. Es tu propia aplicación, así que puedes continuar sin riesgo. El modo personal y las aplicaciones **Interno** no muestran esta pantalla.
- En **Permisos de herramientas**, elige **Permitir siempre**, **Preguntar** o **Bloquear** para cada herramienta y haz clic en **Agregar MCP**.
- Pruébalo con: «Busca el último correo de [nombre]».

**Mantén privado el secreto de cliente. Introdúcelo solo en Mammouth.**

::: info
Si tu conector de Google se desconecta tras aproximadamente una hora, se conectó antes de una corrección de este flujo. Desconéctalo en los **ajustes de conectores** y vuelve a conectarlo una vez.
:::

## Otros servicios de Google disponibles mediante MCP

Las secciones 2 a 4 sirven para todos los servicios: un mismo proyecto y un mismo cliente OAuth pueden usarse para todos. Para cada servicio que quieras usar, habilita **tanto** su API de producto como su API MCP en **[Consola de Google Cloud](https://console.cloud.google.com/) → APIs y servicios**. Usa en Mammouth la URL del servidor MCP correspondiente.

| Servicio | URL del servidor MCP | APIs que habilitar |
|---|---|---|
| Gmail | `https://gmailmcp.googleapis.com/mcp/v1` | Gmail API (`gmail.googleapis.com`); Gmail MCP API (`gmailmcp.googleapis.com`) |
| Drive | `https://drivemcp.googleapis.com/mcp/v1` | Google Drive API (`drive.googleapis.com`); Drive MCP API (`drivemcp.googleapis.com`) |
| Docs | `https://docsmcp.googleapis.com/mcp/v1` | Google Docs API (`docs.googleapis.com`); Docs MCP API (`docsmcp.googleapis.com`) |
| Sheets | `https://sheetsmcp.googleapis.com/mcp/v1` | Google Sheets API (`sheets.googleapis.com`); Sheets MCP API (`sheetsmcp.googleapis.com`) |
| Slides | `https://slidesmcp.googleapis.com/mcp/v1` | Google Slides API (`slides.googleapis.com`); Slides MCP API (`slidesmcp.googleapis.com`) |
| Calendar | `https://calendarmcp.googleapis.com/mcp/v1` | Google Calendar API (`calendar-json.googleapis.com`); Calendar MCP API (`calendarmcp.googleapis.com`) |
| Chat | `https://chatmcp.googleapis.com/mcp/v1` | Google Chat API (`chat.googleapis.com`); Chat MCP API (`chatmcp.googleapis.com`) |
| Tasks | `https://tasksmcp.googleapis.com/mcp/v1` | Tasks MCP API (`tasksmcp.googleapis.com`) |

**Nota:** Tasks no requiere una API de producto independiente. Google también incluye People API, Classroom y Universal Search como versiones preliminares para desarrolladores; su disponibilidad puede variar. [Guía de configuración de Google](https://developers.google.com/workspace/guides/configure-mcp-servers).

**Chat:** para enviar mensajes, [configura también una app de Chat](https://developers.google.com/workspace/guides/configure-mcp-servers#configure-chat-app) en el mismo proyecto. Leer conversaciones no la necesita.
