# MiPanel

MiPanel es una aplicación web SPA de productividad desarrollada con React, TypeScript y Vite. Se despliega como un sitio estático y funciona en navegadores modernos, incluidos Chrome, Edge, Brave, Firefox y Safari.

La versión actual mantiene buscador, reloj, accesos directos reordenables, fondo configurable y calendario mensual. Al conectar Microsoft To Do permite elegir una lista y crear, completar, reabrir, editar o eliminar sus tareas; completar y eliminar requieren confirmación mediante diálogos propios. Sin una cuenta conectada no muestra tareas ni eventos ficticios. El calendario conserva los vencimientos y recordatorios pendientes de todas las listas. Google Calendar se integrará en una fase posterior. El backend Supabase de la arquitectura híbrida está planificado, pero todavía no está implementado.

La decisión y el orden de trabajo del backend están documentados en
[`docs/ARQUITECTURA_HIBRIDA.md`](docs/ARQUITECTURA_HIBRIDA.md). Hasta completar esa
fase, el frontend continúa utilizando MSAL Browser directamente como fallback.

## Requisitos de desarrollo

- Node.js 20.19+ o 22.12+ (se recomienda Node 22 LTS).
- npm.
- Un navegador moderno para probar la SPA.

## Desarrollo y build web

```powershell
cd V:\Proyectos\Git\MiPanel
npm ci
npm run typecheck
npm run build
```

`npm run dev` inicia la web en `http://localhost:5173`. `npm run build` genera una SPA estática en `dist/`, lista para desplegarse en un hosting convencional. No requiere extensión, Manifest V3 ni localhost en producción.

## Publicación en GitHub Pages

El workflow [deploy-pages.yml](.github/workflows/deploy-pages.yml) publica la rama `main` en `https://alaraz1921.github.io/MiPanel/`. En el repositorio, activa una sola vez **Settings → Pages → Build and deployment → Source: GitHub Actions**. Cada push posterior a `main` ejecuta `npm run build:pages`, que fija la ruta pública `/MiPanel/`, y la despliega.

Para incluir Microsoft To Do en el build publicado, crea en **Settings → Secrets and variables → Actions → Variables** la variable `MICROSOFT_CLIENT_ID` con el Client ID de Entra. Opcionalmente crea `MICROSOFT_TENANT` (`common` por defecto). Son valores públicos de una SPA, no secretos. Sin `MICROSOFT_CLIENT_ID`, la página se publica pero no puede cargar tareas remotas.

Para activar Supabase Auth en GitHub Pages, crea también las variables públicas
`SUPABASE_URL` y `SUPABASE_ANON_KEY` en esa misma sección. La clave publishable
no es un secreto; nunca añadas aquí una clave `service_role` ni un client secret.

## Persistencia local

Las preferencias propias se guardan en `localStorage` del navegador y quedan limitadas al origen donde se ejecute MiPanel: accesos directos, imagen de fondo y lista seleccionada. La caché temporal de listas y tareas de Microsoft usa `sessionStorage` durante dos minutos.

No existe migración automática desde los datos de la antigua extensión: `chrome.storage.local` y el origen de la web están aislados.

### Copias de configuración

Pulsa el icono de **Configuración** en la esquina superior derecha para abrir
la página de ajustes. Sus apartados permiten exportar/importar preferencias,
cambiar o quitar el fondo, ver y conectar/desconectar las cuentas de Microsoft
y Google y elegir los calendarios visibles. El botón **Volver al panel** conserva
las sesiones y el mes mostrado; también funciona la navegación del navegador.
No hay un botón de fondo separado en la página principal.

Desde el apartado **Exportar / importar configuración** puedes crear o restaurar una
copia `MiPanel-configuracion-AAAA-MM-DD.json`. Incluye accesos y su orden,
iconos personalizados, fondo, lista Microsoft seleccionada y calendarios Google
visibles. Las imágenes se incluyen en el archivo; no depende de rutas del equipo.

La importación valida el formato y muestra el contenido antes de pedir
confirmación para sustituir las preferencias. Puedes exportar primero la
configuración actual. Los cambios se aplican inmediatamente; si falta espacio,
se restaura la configuración anterior. El máximo por archivo es 16 MB, pero la
capacidad del almacenamiento del navegador puede ser menor.

La copia no contiene sesiones, contraseñas, tokens, tareas ni eventos. En otro
equipo debes conectar las mismas cuentas para recuperar sus datos y selecciones.
Solo admite el formato de copia versionado de MiPanel, no volcados arbitrarios
de almacenamiento de la antigua extensión. La sincronización cloud sigue
pendiente; esta función funciona sin cuenta conectada.

Pruebas reproducibles: `node scripts/verify-configuration.cjs`.

Los accesos directos utilizan el favicon web convencional de cada dominio. El favicon dinámico que proporcionaba Chromium a la antigua extensión no forma parte de las APIs web estándar.

## Carpetas de accesos y nueva pestaña

En **Configuración → Apariencia** puedes **Ocultar el buscador** (se conserva su
espacio para no mover los paneles) y graduar la **Opacidad del fondo de las tarjetas
de accesos directos** de 0 a 100 %. Se aplica al panel y a los enlaces dentro de
carpetas, sin atenuar sus iconos o nombres. Ambos ajustes se incluyen en las copias;
las anteriores mantienen el aspecto original.

En **Configuración → Distribución** puedes ajustar la distancia vertical entre
accesos y buscador, y entre buscador y paneles, de forma independiente (0–2000 px).
Deja el campo vacío para mantener la distribución automática o usa **Restablecer
distancias automáticas**. Se guarda al cambiar los valores y se incluye en las copias.

En **Añadir**, elige **Carpeta** e indica su nombre. Al abrirla verás sus enlaces
en una ventana; allí puedes añadir otros. Para agrupar un enlace existente,
arrástralo sobre la carpeta o usa **Editar → Carpeta** en su menú contextual
(clic derecho, pulsación prolongada en móvil o Mayús+F10 con teclado).
**Panel principal** en el editor o **Sacar al panel** permite desagruparlo.
Puedes renombrar, reordenar y eliminar carpetas; al borrarlas, sus enlaces vuelven
al panel. No se admiten carpetas dentro de otras carpetas.

En **Configuración → Accesos directos → Abrir accesos directos en**, elige
**Pestaña actual** o **Pestaña nueva**. Se aplica también a los enlaces de las
carpetas y se guarda en las copias de configuración, conservando la preferencia anterior.
La posición de una nueva pestaña la decide el navegador: la SPA no puede elegir
entre después de la actual o al final. Controlarla requeriría una extensión con
la API de pestañas; no se ha añadido ninguna extensión ni una preferencia sin efecto.

## Crear eventos Google

Conecta Google y autoriza la edición de eventos desde Configuración. En el
calendario pulsa **+ Nuevo evento**, o abre un día y utiliza ese mismo botón
para partir de su fecha. Elige un calendario con permiso de escritura y completa
título y **Fecha**. Mantén **Todo el día** marcado para un evento de día completo;
al desmarcarlo aparece **Hora**, obligatoria. El fin se calcula cinco minutos después
(al día siguiente si cruza medianoche).
Esta misma simplificación se aplica al editar eventos existentes. Al guardar se muestra
el evento y se activa la visibilidad del calendario de destino si estaba oculto.
No se crean eventos en calendarios de solo lectura ni se solicitan permisos nuevos.

Los avisos existentes o predeterminados se conservan. Se mantiene el comportamiento
actual para eventos de día completo, incluido el aviso a las 00:00 observado y
aceptado por el usuario; no se fuerza un aviso a las 08:00.

La creación requiere la versión actualizada de la función `google-calendar`:
`supabase functions deploy google-calendar --project-ref qfcwoinwtvufjlgrdsxf`.
Pruebas automatizadas: `node scripts/verify-calendar.cjs`; la validación con cuentas
reales se realiza aparte.

## Microsoft To Do — configuración

Para renovar el secreto de Microsoft Entra antes de que caduque, sigue los
[pasos de rotación en Supabase](docs/VAULT_MICROSOFT_SUPABASE.md#rotar-el-secreto-de-microsoft-entra).

La integración usa Supabase Auth con Azure cuando `VITE_SUPABASE_URL` y
`VITE_SUPABASE_ANON_KEY` están configuradas. MSAL Browser se conserva como
fallback local. El permiso delegado `Tasks.ReadWrite` es necesario para editar
tareas. MiPanel no escribe manualmente client secrets ni refresh tokens.

En Supabase, en **Authentication → URL Configuration**, registra:

```text
Site URL: https://alaraz1921.github.io/MiPanel/
Additional Redirect URLs:
https://alaraz1921.github.io/MiPanel/
http://localhost:5173/
```

La integración solicita `openid profile email offline_access` y
`https://graph.microsoft.com/Tasks.ReadWrite`. El SDK de Supabase administra la
sesión persistente del usuario; la siguiente etapa trasladará las llamadas de
Graph a Edge Functions para que el frontend no tenga que utilizarlas
directamente. La función `microsoft-graph` está desplegada, limita las rutas a
Microsoft To Do y no persiste el access token de Microsoft, pero permanece en
diagnóstico; la versión actual consulta Graph directamente como fallback.

La aplicación se registra y configura una sola vez por el desarrollador. Esa configuración técnica no se solicita a cada usuario.

1. En Microsoft Entra abre **Identidad > Aplicaciones > Registros de aplicaciones > MiPanel > Autenticación**. Añade una plataforma **Aplicación de página única (SPA)** y registra:

   ```text
   http://localhost:5173/microsoft-auth-redirect.html
   https://alaraz1921.github.io/MiPanel/microsoft-auth-redirect.html
   ```

   Si se usa un dominio propio, sustituye el segundo valor por su URL HTTPS exacta terminada en `microsoft-auth-redirect.html`. Conserva los redirects de extensión antiguos mientras sigan siendo necesarios.

2. Añade Microsoft Graph → permisos delegados → `Tasks.ReadWrite`.
3. Crea `.env.local` con la configuración pública de la aplicación:

   ```dotenv
   VITE_MICROSOFT_CLIENT_ID=<application-client-id>
   VITE_MICROSOFT_TENANT=common
   # Opcional; por defecto se calcula desde la URL actual y la ruta base.
   VITE_MICROSOFT_REDIRECT_URI=
   ```

4. Ejecuta `npm run dev` y pulsa **Conectar Microsoft**. El usuario verá el selector o formulario de identificación de Microsoft en una ventana emergente.

Configurar el permiso en Entra permite que la aplicación lo solicite, pero no actualiza los tokens ya emitidos. Tras cambiar permisos, desconecta y vuelve a conectar la cuenta para renovar el consentimiento.

MSAL mantiene su caché para compartir sesión entre pestañas. Al cerrarse por completo el navegador, MiPanel conserva únicamente el identificador de la última cuenta e intenta restaurar la sesión de forma silenciosa; no escribe access tokens ni refresh tokens por su cuenta. El resultado depende de que la sesión de Microsoft siga activa y de que el navegador permita esa comprobación. **Desconectar** elimina tanto la caché de MSAL como ese identificador local. MiPanel nunca solicita contraseñas ni client secrets.

Al pulsar **Conectar Microsoft**, la ventana de Microsoft reutiliza su sesión web existente cuando está disponible; no se fuerza un selector de cuenta ni se vuelven a pedir credenciales salvo que la sesión de Microsoft haya caducado.

La URL de redirect debe estar registrada como tipo **SPA**, tanto para localhost como para producción. Si no se configura así, Microsoft bloqueará el intercambio de código por CORS.

## Seguridad y CI

- No existe manifiesto ni permisos de extensión.
- La escritura se limita a las operaciones de tareas documentadas mediante Microsoft Graph.
- Todo JavaScript se empaqueta localmente; no hay scripts remotos.
- Las variables `VITE_*` son públicas porque terminan en el bundle. Nunca deben contener secretos.
- MiPanel no escribe refresh tokens en `localStorage`, `sessionStorage` ni Git.
- `.github/workflows/ci-extension.yml` ejecuta `npm ci`, typecheck y build y valida `dist/index.html` y `dist/assets/`.

Cuando se implemente la arquitectura híbrida, los secretos de Microsoft se
configurarán únicamente en Supabase Edge Functions. Nunca se incluirán en
variables `VITE_*`, Git o el bundle.

GitHub es la fuente principal: <https://github.com/alaraz1921/MiPanel>. Esta carpeta es únicamente la copia de trabajo local.
