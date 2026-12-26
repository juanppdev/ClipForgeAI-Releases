# ClipForge AI · K5.2 — Preparación de la beta pública

**Estado:** borrador. K5.1 (0.1.8) validada por el desarrollador el 26 de diciembre de 2026. La web y la distribución pública todavía no están aprobadas. Responsable y contacto público autorizados: Juan Pablo Patiño Lopez (MundoCode), juanppdev@gmail.com. Primera distribución prevista: beta gratuita, con posibilidad de planes de pago futuros.

## K.5.5 — Dominio y revisión

URL elegida: https://juanppdev.github.io/ClipForgeAI-Releases/ (prevista, no se presupone que esté publicada ni que Google acepte este dominio). Confirmar que Google permite verificar el sitio y su dominio autorizado. En caso contrario, elegir un dominio propio bajo control del responsable y configurar DNS y GitHub Pages.

Antes de publicar como política vigente:
- [x] Validación técnica y funcional de K5.1 comunicada por el desarrollador.
- [ ] Revisión jurídica de privacidad y términos: bases, destinatarios, transferencias, soporte, alojamiento, derechos y plazos, licencia de distribución y aviso legal (Impressum) si corresponde. No publicar una dirección personal sin autorización.
- [ ] Comprobar la aceptación previa de la privacidad de ClipForge AI y los términos aplicables en el flujo de conexión y uso de YouTube. En K5.1 aparecen los enlaces, pero queda por verificar/implementar una aceptación explícita de la política, incluida la migración de conexiones existentes sin perder sus datos. La autorización de Google no equivale por sí sola a aceptar esta política.
- [ ] Comprobar las licencias y avisos de los componentes redistribuidos (incluidos Python, FFmpeg y los modelos que se distribuyan).

## K.5.6 — GitHub Pages

Solo después de cerrar la revisión de la web:
1. Integrar la rama `website-k4-draft` a main revisando el diff. No sobrescribir otros cambios.
2. En Settings → Pages → Build and deployment, elegir Deploy from a branch, main, /docs y Save.
3. Abrir la portada, privacy.html, terms.html y support.html por HTTPS sin sesión. Confirmar que el sitio es accesible y que los enlaces funcionan.
4. Si Google pide demostrar propiedad del dominio, seguir el método que permita para la propiedad correspondiente en Search Console; si ofrece archivo HTML, usar el archivo exacto generado por Google, sin inventar su contenido. No confundir propiedad de una URL con aceptación de un dominio autorizado por OAuth.

## K.5.7 — Google Auth Platform

Abrir https://console.cloud.google.com/auth/ y elegir el proyecto ClipForge AI existente. Mantener el cliente OAuth de escritorio existente.
- Branding: nombre ClipForge AI, correo de soporte, contacto del desarrollador, portada, privacidad y términos. Usar las URLs públicas verificadas de la web; no una página de repositorio o borrador. Registrar el dominio autorizado que Google acepte y pueda verificar.
- Audience: revisar usuarios de prueba y configuración External. Cambiar a producción únicamente cuando el expediente de verificación esté preparado; estar en producción no significa estar verificado.
- Data Access: confirmar los permisos solicitados por el código de K5.1:

| Permiso | Función |
| --- | --- |
| youtube.readonly | Identificar canales propios y consultar vídeos y estadísticas. |
| youtube.upload | Subir vídeo y miniatura autorizados y programar la subida. |
| youtube.force-ssl | Gestionar metadatos, privacidad y programación de vídeos existentes. |
| yt-analytics.readonly | Consultar informes históricos oficiales. |

Verificar las categorías de permisos que indica Google. No agregar permisos no utilizados. Cada permiso adicional se solicita cuando se habilita su función.

## K.5.8 — Expediente de verificación

Preparar vídeo de demostración en una cuenta de prueba: autorización real en navegador, pantalla de consentimiento y scopes coincidentes (interfaz de consentimiento en inglés), conexión, lectura, subida privada, gestión, analítica, privacidad y revocación. Proteger tokens, claves, rutas personales y archivos de terceros. Justificar cada permiso en Data Access. Revisar además requisitos de cuota/auditoría de YouTube en el proyecto. Son verificaciones independientes; no se presume aprobación por haber conectado testers.

## K.5.9 — Instalador y actualizaciones

Una vez aprobada la política y completados los requisitos de Google, configurar el cliente de distribución local, sin copiar el JSON a GitHub:

```powershell
cd D:\Proyectos\ClipForgeAI
# $oauthJson debe apuntar al JSON de cliente OAuth de escritorio existente.
$privacyUrl = 'https://juanppdev.github.io/ClipForgeAI-Releases/privacy.html'
.\ai-engine\.venv\Scripts\python.exe .\scripts\configure-youtube-distribution.py --client "$oauthJson" --privacy-policy-url "$privacyUrl" --replace --public
.\ai-engine\.venv\Scripts\python.exe .\scripts\configure-youtube-distribution.py --check --public
```

Estas comprobaciones solo validan la configuración local. No usar `-Public` como atajo antes de completar las comprobaciones anteriores. Conservar la clave de firma Tauri existente y su contraseña fuera del repositorio. Validar primero un instalador de ensayo en un perfil Windows limpio y probar una actualización de extremo a extremo; no modificar latest de producción durante el ensayo. La firma de actualización de Tauri no reemplaza Authenticode.

## Referencias oficiales
- https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
- https://support.google.com/cloud/answer/13807376
- https://support.google.com/cloud/answer/15549049
- https://support.google.com/cloud/answer/15549135
- https://support.google.com/cloud/answer/13461325
- https://developers.google.com/youtube/terms/developer-policies
- https://developers.google.com/youtube/data/guides/quota_and_compliance_audits
- https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng/
- https://www.gesetze-im-internet.de/ddg/__5.html
