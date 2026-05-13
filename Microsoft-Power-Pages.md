# Monitoreo y observabilidad con Azure Application Insights

---

## Objetivo

Implementar monitoreo y observabilidad en Power Pages mediante Azure Application Insights para obtener:

- Page Views
- Browser Telemetry
- Exceptions
- Performance Metrics
- Client-side Tracking

---

## Requisitos
- Power Pages
- Azure Application Insights
- Permisos de administrador sobre:
  - Azure Portal
  - Power Pages
  - Portal Management

---

## Arquitectura

```text
Power Pages
    ↓
Application Insights SDK
    ↓
Azure Monitor / Application Insights
```

---

## Implementación

### I. Crear Application Insights

1. Ingresar a Azure Portal.
2. Crear un recurso:
   - Tipo: `Application Insights`
3. Seleccionar:
   - Subscription
   - Resource Group
   - Región
4. Copiar el `Connection String`.

Ejemplo:

```text
InstrumentationKey=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx;
IngestionEndpoint=https://eastus-8.in.applicationinsights.azure.com/;
LiveEndpoint=https://eastus.livediagnostics.monitor.azure.com/;
```


### II. Site Setting (Configuración de Sitio) en Power Pages

El Site Setting `HTTP/Content-Security-Policy` actualmente existe en el portal asi que al modificarlo se debe validar que este continua **activo** o en su defecto **desactivarlo** y **volverlo a activar**.

- **Configuración CSP:** Modificar el Site Setting (Configuración de Sitio)
   -  Nombre: `HTTP/Content-Security-Policy`
   -  Valor: 
```text
default-src 'self';

script-src 'self' 'unsafe-inline' 'unsafe-eval'
https://content.powerapps.com
https://*.powerapps.com
https://*.powerappsportals.com
https://js.monitor.azure.com
https://dc.applicationinsights.azure.com
https://*.applicationinsights.azure.com;

connect-src 'self'
https://content.powerapps.com
https://*.powerapps.com
https://*.powerappsportals.com
https://js.monitor.azure.com
https://dc.applicationinsights.azure.com
https://*.applicationinsights.azure.com;

img-src 'self' data: blob: https:;

style-src 'self' 'unsafe-inline' https: blob;

font-src 'self' data: https:;
```

> **Importante:**
> Sin esta configuración CSP, Power Pages puede bloquear:
> - scripts internos
> - telemetría
> - carga del SDK de Application Insights
> - se debe sincronizar la power page


### III. Content Snippets (Fragmentos de Contenido) en Power Page

En Power Pages agregar el siguiente Content Snippet:

- **Name:** Tracking Code
- **Value:** Reemplazar {CONNECTION_STRING} por el valor real del Connection String

```javascript
<script type="text/javascript">
var appInsights=window.appInsights||function(config){
function r(config){t[config]=function(){var i=arguments;t.queue.push(function(){t[config].apply(t,i)})}}
var t={config:config},u=document,e=window,o="script",s=u.createElement(o),i,f;
for(s.src="https://js.monitor.azure.com/scripts/b/ai.2.min.js",
s.async=!0,u.getElementsByTagName(o)[0].parentNode.appendChild(s),
t.cookie=u.cookie,t.queue=[],i=["trackEvent","trackPageView","trackException","trackTrace","trackDependencyData","trackMetric","trackPageViewPerformance","startTrackPage","stopTrackPage","startTrackEvent","stopTrackEvent","addTelemetryInitializer","setAuthenticatedUserContext","clearAuthenticatedUserContext","flush"],
f=0;f<i.length;f++)r(i[f]);
return t
}({
connectionString:"{CONNECTION_STRING}"
});

window.appInsights=appInsights;
appInsights.trackPageView();
</script>
```

> **Importante:**
> Se debe sincronizar la power page


### IV. Limpiar Cache (Opcional)

Después de aplicar cambios:

```text
https://YOUR_PORTAL/_services/about
```

Seleccionar:
- Clear Cache

> **Alternativa:**  
> Reiniciar el sitio desde Power Pages Admin Center.


### V. Validar carga del SDK en la Power Page

- Abrimos el Navegador
- Accedemos a la página
- Abrimos la consola del Navegador
- Escribimos el siguiente comando

```javascript
window.appInsights
```

Resultado esperado:

```javascript
{cookie: 'timezoneoffset=300;.... : Object
```


### VI. Validar Telemetría

En Azure Portal:

```text
Application Insights → Live Metrics
```

Navegar por el portal y verificar:
- tráfico en tiempo real
- page views
- requests
- browser telemetry

---

## Troubleshooting (Solución de problemas)

1. Error: Executing inline script violates CSP
   - **Causa:** La política CSP bloquea scripts inline requeridos por Power Pages.
   - **Solución:** Agregar `'unsafe-inline'` a `script-src`.
2. Error: Loading the script https://content.powerapps.com...
   - **Causa:** Power Pages carga scripts internos desde `content.powerapps.com`.
   - **Solución:** Agregar `https://content.powerapps.com` a `script-src`.
3. Error: Loading the script https://js.monitor.azure.com...
   - **Causa:** El SDK de Application Insights está bloqueado por CSP.
   - **Solución:** Agregar `https://js.monitor.azure.com` a `script-src`.

---

## Buenas prácticas

- Mantener CSP lo más restrictiva posible.
- Documentar cambios de seguridad.
- Validar telemetría en ambientes QA antes de producción.
- Utilizar Connection String en lugar de Instrumentation Key.
- Revisar Live Metrics después de cada despliegue.

---

## Referencias

- [Azure Application Insights](https://learn.microsoft.com/es-es/azure/azure-monitor/app/app-insights-overview?tabs=webapps)
- [Power Pages - Administrar la directiva de seguridad de contenido del sitio](https://learn.microsoft.com/es-es/power-pages/security/manage-content-security-policy)