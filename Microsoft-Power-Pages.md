## Monitoreo con Azure Application Insights
Configuración de Azure Application Insights en Power Pages incluyendo configuración CSP.

### Requisitos
- Power Pages
- Azure Application Insights

---

### Paso a Paso

**I. Crear Application Insights**
1. Ir a Azure Portal
2. Crear recurso Application Insights
3. Copiar Connection String

**II. Power Page: Modificar Site Settings (Configuración de Sitio)**

| Name | Value |
| ---- | ----- |
| HTTP/Content-Security-Policy | default-src 'self';  script-src 'self' 'unsafe-inline' https://content.powerapps.com https://*.powerapps.com https://*.powerappsportals.com https://js.monitor.azure.com https://dc.applicationinsights.azure.com https://*.applicationinsights.azure.com;  connect-src 'self' https://dc.applicationinsights.azure.com https://*.applicationinsights.azure.com;  img-src 'self' data: blob: https:;  style-src 'self' 'unsafe-inline' https:;  font-src 'self' data: https:; |

> **Nota:** Sincronizar el sitio de Power Page.

**III. Power Page: Agregar Content Snippets (Fragmentos de Contenido)**

* Name: Tracking Code
* Value: Reemplazar {CONNECTION_STRING}
´´´javascript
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
´´´


**IV. Limpiar Cache (Opcional)**

```text
https://YOUR_PORTAL/_services/about
```

> **Nota:** Tambien puede reiniciar el sitio de Power Page.

**V. Validación**

En la página de Power Page, abrimos la consola e ingresamos lo siguiente:

```javascript
window.appInsights
```

Resultado esperado:

```javascript
{cookie: 'timezoneoffset=300;.... : Object
```