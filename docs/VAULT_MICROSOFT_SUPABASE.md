# Vault de Microsoft en Supabase

Esta fase permite que MiPanel conserve la autorización de Microsoft sin exponer
credenciales de renovación al navegador. El flujo actual directo con Graph sigue
activo hasta que este vault esté configurado y se haya validado con una cuenta
real.

## Qué guarda

La migración `202610050001_microsoft_credentials.sql` crea una tabla sin
políticas RLS para clientes. Solo las Edge Functions, usando la service role,
pueden acceder a ella. El valor almacenado es un refresh token cifrado con
AES-GCM; no se guarda ningún token en texto plano en la base de datos ni en la
aplicación web.

`microsoft-credentials` recibe un refresh token solamente al terminar un login
de Azure, lo cifra y lo asocia al usuario autenticado de Supabase. Al
desconectar, MiPanel solicita su borrado antes de cerrar sesión.

`microsoft-graph` obtiene y descifra esa credencial en el servidor, solicita un
access token temporal a Microsoft y llama a Graph. Si Microsoft rota el refresh
token, la función reemplaza el valor cifrado.

## Configuración necesaria en Supabase

1. Aplicar la migración SQL desde el panel de Supabase o con `supabase db push`.
2. Desplegar las funciones `microsoft-credentials` y `microsoft-graph`.
3. En **Edge Function Secrets**, definir estos valores sin incorporarlos a Git
   ni a variables `VITE_*`:

   - `MICROSOFT_CLIENT_ID`: identificador público de la aplicación Entra.
   - `MICROSOFT_CLIENT_SECRET`: secreto actual de la aplicación Entra.
   - `MICROSOFT_TENANT`: `common` si se admiten ambos tipos de cuenta, o el ID
     del tenant si se restringe a uno.
   - `MICROSOFT_TOKEN_ENCRYPTION_KEY`: clave aleatoria de 32 bytes codificada en
     Base64. Consérvala en un gestor de contraseñas: perderla impide descifrar
     las conexiones existentes y obliga a reconectarlas.

4. Después del despliegue, desconectar y volver a conectar Microsoft una vez.
   Esto permite a MiPanel guardar la credencial de renovación cifrada.

## Rotar el secreto de Microsoft Entra

Haz la rotación antes de que caduque el secreto anterior. Supabase Auth usa el
secreto para completar el inicio de sesión con Microsoft. Las Edge Functions
`microsoft-credentials` y `microsoft-graph` usan su propia configuración para
validar y renovar la autorización de Microsoft To Do.

1. En **Microsoft Entra → Registros de aplicaciones → MiPanel → Certificados y
   secretos → Secretos de cliente**, crea un secreto en el registro existente.
   Copia el campo **Valor** en el momento de crearlo. El **Id. del secreto** es
   otro campo. Mantén activo el secreto anterior hasta verificar la rotación.
2. En el proyecto Supabase que usa la web publicada, abre **Authentication →
   Providers → Azure**. Pega el nuevo **Valor** en el campo del secreto y guarda.
3. En ese mismo proyecto, abre **Edge Functions → Secrets**. Actualiza
   `MICROSOFT_CLIENT_SECRET` con el mismo **Valor** y guarda.
4. En MiPanel, abre **Configuración → Microsoft**, desconecta y vuelve a conectar
   la cuenta. Comprueba que se cargan las listas y tareas y que **Actualizar**
   funciona. Una vez verificado, puedes retirar el secreto anterior en Entra.

El **Id. de aplicación (cliente)** de Entra se conserva al rotar un secreto.
Es el valor del Client ID del proveedor Azure, de `MICROSOFT_CLIENT_ID` en Edge
Functions y de la variable `MICROSOFT_CLIENT_ID` en **GitHub →
Settings → Secrets and variables → Actions → Variables**. La rotación se aplica
al guardar en Supabase y no requiere desplegar GitHub Pages ni las Edge
Functions. Guarda el valor del secreto solo en los dos campos de Supabase
indicados y mantenlo fuera de GitHub, del repositorio y de las variables `VITE_*`.

Si MiPanel muestra **AADSTS7000215** tras reconectar, comprueba los dos campos
de Supabase. Si aparece «Revisa el secreto y el Client ID del backend», empieza
por **Edge Functions → Secrets**. Confirma que el valor se copió completo y que
`MICROSOFT_CLIENT_ID` corresponde al registro de Entra donde lo creaste.

[Configuración del proveedor Azure en Supabase](https://supabase.com/docs/guides/auth/social-sign-in/auth-azure) ·
[Secretos de Edge Functions](https://supabase.com/docs/guides/functions/secrets)

## Activación controlada

El frontend continúa intencionadamente con la llamada directa a Graph. No debe
activarse el backend hasta validar los pasos anteriores y una carga real de
listas y tareas. La Edge Function deja de aceptar el header
`x-microsoft-access-token`: solo admite una sesión de Supabase y nunca devuelve
tokens de Microsoft al navegador.

Al activar el backend, comprobar como mínimo: conexión nueva, recarga de la
página, reinicio completo del navegador, actualización de tareas, edición y
desconexión. Si algo falla, volver temporalmente al camino directo evita perder
la funcionalidad existente.
