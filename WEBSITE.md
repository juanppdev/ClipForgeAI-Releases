# ClipForge AI · K5.4 — Preparación de verificación OAuth pública

**Estado:** borrador. K5.3 (0.1.9) validada por el desarrollador el 26 de diciembre de 2026. La web y la distribución pública todavía no están aprobadas. Responsable y contacto público autorizados: Juan Pablo Patiño Lopez (MundoCode), juanppdev@gmail.com. Primera distribución prevista: beta gratuita, con posibilidad de planes de pago futuros.

## K.5.5 — Dominio y revisión

URL elegida: https://juanppdev.github.io/ClipForgeAI-Releases/ (prevista, no se presupone que esté publicada ni que Google acepte este dominio). Confirmar que Google permite verificar el sitio y su dominio autorizado. En caso contrario, elegir un dominio propio bajo control del responsable y configurar DNS y GitHub Pages.

Antes de publicar como política vigente:
- [x] Validación técnica y funcional de K5.1 comunicada por el desarrollador.
- [ ] Revisión jurídica de privacidad y términos: bases, destinatarios, transferencias, soporte, alojamiento, derechos y plazos, licencia de distribución y aviso legal (Impressum) si corresponde. No publicar una dirección personal sin autorización.
- [x] Aceptación previa verificada por el desarrollador en K5.3 (0.1.9), incluido bloqueo de funciones de YouTube, conservación de conexiones y persistencia. La autorización de Google no equivale por sí sola a aceptar esta política.
- [x] Plazo ordinario propuesto de soporte elegido: eliminación cuando ya no sea necesaria, máximo de 90 días desde la resolución. La revisión jurídica y su puesta en práctica siguen pendientes.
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
- Data Access: confirmar los permisos solicitados por el código de K5.3:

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

Una vez aprobada y publicada la política, configurar el cliente de distribución local para preparar la demostración de verificación; no copiar el JSON a GitHub. No esperar a la aprobación OAuth para que el vídeo pueda mostrar la URL real. La distribución pública sí debe esperar a la aprobación y a todas las comprobaciones:

```powershell
cd D:\Proyectos\ClipForgeAI
$oauthJson = (Read-Host 'Ruta absoluta al JSON de cliente OAuth de escritorio existente').Trim('"')
if (-not (Test-Path -LiteralPath $oauthJson -PathType Leaf)) { throw 'JSON no encontrado' }
$privacyUrl = 'https://juanppdev.github.io/ClipForgeAI-Releases/privacy.html'
.\ai-engine\.venv\Scripts\python.exe .\scripts\configure-youtube-distribution.py --client "$oauthJson" --privacy-policy-url "$privacyUrl" --replace --public
if ($LASTEXITCODE -ne 0) { throw 'Configuración fallida' }
.\ai-engine\.venv\Scripts\python.exe .\scripts\configure-youtube-distribution.py --check --public
```

El parámetro --public del script de configuración valida los requisitos locales; no publica el instalador ni verifica Google OAuth. Si cambia materialmente la política en la misma URL, revisar/incrementar POLICY_REVISION en youtube_consent.py antes de distribuir para requerir nueva aceptación. No usar `-Public` como atajo antes de completar las comprobaciones anteriores. Conservar la clave de firma Tauri existente y su contraseña fuera del repositorio. Validar primero un instalador de ensayo en un perfil Windows limpio y probar una actualización de extremo a extremo; no modificar latest de producción durante el ensayo. La firma de actualización de Tauri no reemplaza Authenticode.

## K.5.15 — Revisión del borrador K5.4

- [x] Textos de privacidad, condiciones, soporte y portada actualizados para revisión.
- [x] Justificaciones de scopes y guía de demostración preparadas en [GOOGLE-VERIFICATION.md](GOOGLE-VERIFICATION.md).
- [ ] Profesional revisa RGPD, alcance de licencia beta, aviso legal (incluido §5 DDG si procede), proveedores, plazos y mecanismos de transferencias.
- [ ] Responsable aprueba texto definitivo y cualquier dato público adicional. No se debe publicar una dirección privada sin autorización.
- [ ] Aplicar en la gestión real del correo el plazo elegido y comprobar derechos de los usuarios.

## K.5.16 — Publicar y acreditar el dominio (después de aprobar K.5.15)

Seguir K.5.6. En Search Console, intentar una propiedad del prefijo de URL https://juanppdev.github.io/ClipForgeAI-Releases/. Si ofrece verificación por HTML, publicar exactamente el archivo que proporciona Google bajo /docs y verificarlo. La propiedad de prefijo no garantiza que Google OAuth acepte juanppdev.github.io como dominio autorizado: si el flujo requiere un dominio que no puedas acreditar, usar uno propio bajo tu control. No confundir la URL de portada y el dominio autorizado (sin ruta).

## K.5.17 — Preparar la marca y el cliente de ensayo

Seguir K.5.7 y el inicio de K.5.9. Verificar la política vigente en el diálogo de aceptación de una cuenta de prueba. Mantener el cliente de escritorio existente; no generar credenciales diferentes sin necesidad. Comprobar que la configuración local ignorada por Git no aparece en los cambios que se subirán.

## K.5.18 — Demostración real y verificación

Seguir [GOOGLE-VERIFICATION.md](GOOGLE-VERIFICATION.md). Grabar la aplicación real y la autorización del navegador, incluyendo permisos adicionales y revocación. Enviar el expediente solo tras la revisión final y cuando el proyecto cumpla los requisitos de Google. El estado de producción y la verificación de marca/permisos no son equivalentes.

## K.5.19 — Verificar distribución

Una vez aprobados los requisitos de Google, ejecutar las comprobaciones de K.5.9: revisar redistribución, verificar firma y actualización, probar instalador en Windows limpio con una cuenta externa y comprobar desconexión. No usar la cuenta de otro usuario sin su autorización. No publicar latest.json ni activar la distribución pública con un instalador no validado.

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
