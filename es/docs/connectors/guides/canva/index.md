# Conectar Canva a Mammouth

Necesitas una cuenta de Canva y una suscripción activa de Mammouth.

## A. Crear las credenciales de Canva

1. En el [portal para desarrolladores de Canva](https://www.canva.dev/docs/), abre **Your apps** y haz clic en **Create an app**.
2. Pon a tu aplicación un nombre de hasta 18 caracteres, por ejemplo, `Mammouth`.
3. En **Who can use your app?**, elige **Anyone on Canva** para el uso habitual. **Restricted to your Canva team** es para equipos Enterprise. Esta elección es definitiva. Después, haz clic en **Create app**.
4. Ve a **Outside Canva** y haz clic en **Start integrating**.
5. En **Configuration → Integration methods**, activa **Canva MCP**.
6. En **Credentials**, copia el **Client ID**; después, haz clic en **Generate secret** y copia el **Client secret**. ⚠️ El secreto solo se muestra una vez.
7. En **Outside Canva → Redirect URLs**, añade exactamente esta URL:
   ```
   https://mammouth.ai/api/mcp/oauth/callback
   ```

## B. Añadir el conector en Mammouth

8. Abre los [ajustes de conectores](https://mammouth.ai/app/account/settings/connectors) y añade el conector de Canva.
9. Pega el **Client ID** y el **Client secret** en el formulario OAuth.

10. Haz clic en **Continue** y autoriza el acceso en la ventana de Canva.
11. En **Tool permissions**, elige **Always allow**, **Ask** o **Block** para cada herramienta (**Ask** es recomendable para las modificaciones) y haz clic en **Add MCP**.

## C. Probar la conexión

12. En un chat, pregunta: «Muéstrame el diseño de Canva que modifiqué más recientemente».

Para obtener más información, consulta la [documentación de Canva](https://www.canva.dev/docs/).

---

👉 [**Volver a Conectores**](../../)
