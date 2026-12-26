# ClipForge AI · K5.4 — Google OAuth verification dossier

**Status: DRAFT FOR REVIEW — not submitted to Google**  
Application: ClipForge AI, desktop for Windows, version 0.1.9 tested by developer.  
Project: MundoCode (independent developer Juan Pablo Patiño Lopez).  
Contact: juanppdev@gmail.com.  
Intended availability: free public beta. No paid plan at launch.  
Proposed homepage: https://juanppdev.github.io/ClipForgeAI-Releases/  
Proposed privacy URL: https://juanppdev.github.io/ClipForgeAI-Releases/privacy.html  
Proposed terms URL: https://juanppdev.github.io/ClipForgeAI-Releases/terms.html  
These URLs must serve the approved documents before submission. Confirm domain eligibility and ownership in Google. A GitHub Pages URL alone is not proof of OAuth domain ownership.

## Application description (English draft)

ClipForge AI is a Windows desktop application that enables creators to edit their own recordings, create short clips and thumbnails locally, prepare editorial content, and manage publishing workflows. The optional YouTube integration allows the authorizing user to connect their own channel, select locally prepared videos and thumbnails, upload and manage those videos, schedule publication, and view official channel and video performance reports. The application does not require Google access for local editing. Google permissions are requested when the corresponding feature is enabled. Users can revoke access or remove local connections from the application.

## Requested data access — copy-ready English drafts

Submit only scopes actually requested by the OAuth client. Confirm classification in Google Auth Platform. The following descriptions reflect the K5.3 implementation and must match the recorded UI and real API calls.

### https://www.googleapis.com/auth/youtube.readonly

ClipForge AI uses this scope to identify the authorizing user's YouTube channel, display the connected channel's name and identifier, retrieve its existing videos and metadata, show available public and owner-authorized channel statistics, and verify connected accounts and upload results. Read-only access is necessary to associate a publishing operation with the correct channel and avoid using the wrong account. Access is initiated through the connected-account workflow. It does not permit the application to upload or change a video.

### https://www.googleapis.com/auth/youtube.upload

This scope enables the user to upload their explicitly selected local video and thumbnail to the selected authorized YouTube channel, set the requested metadata and privacy, schedule publication where supported, and monitor or resume the upload. The user must enable upload permission and confirm the upload or enqueue the selected publication. Original local files are not changed. Read-only access alone cannot perform uploads.

### https://www.googleapis.com/auth/youtube.force-ssl

This scope is requested only when the user enables management of existing YouTube videos (alongside previously needed scopes). It enables the user to update title, description, privacy, scheduling and thumbnail for an already uploaded video without uploading the file again. These changes are explicitly chosen by the authorizing user. The application does not use this scope to modify unrelated resources, delete videos, or access comments, playlists, or subscriptions. Upload permission by itself does not provide the required existing-video management operations.

### https://www.googleapis.com/auth/yt-analytics.readonly

This scope is requested when the user enables advanced analytics. It enables official YouTube Analytics reports for the authorizing user's channel and videos, including views, watch time, average view duration, and subscriber gains and losses for the chosen historical periods. The application displays reports and lets the user export selected reports locally. YouTube Data API statistics alone do not provide the historical metrics needed for this feature. This access is read-only and does not request revenue or monetary analytics.

## Data handling (English draft)

The YouTube integration communicates with Google APIs and runs on the user's Windows device. Authorization credentials are held locally with Windows DPAPI protection; the application does not request Google passwords. Users explicitly accept the privacy information before using YouTube features. Authorized data is used for the requested YouTube operations and reports, not sold or used for personalized advertising or AI model training. The built-in editorial recommendation model does not receive YouTube Analytics reports. Analytics reports have a 15-minute local validity period; local remote metadata and video receipts are refreshed or removed according to the application's retention rules (review receipts at 21 days, remove stale remote data at 30 days when not renewed). Revoking a connection removes associated credentials and controlled local API data; user-created projects, original files and independently exported files are not automatically deleted. A local marker without YouTube API data prevents accidental repeat uploads. Cleanup runs while the application is open and upon later use after closure. The initial local profile and account connections remain separate on each Windows user profile.

## Guion de demostración real (español)

No presentar una simulación ni una captura fabricada. Usar un canal de prueba propio/autorizado. No mostrar contraseñas, tokens, secretos OAuth, claves privadas Tauri, rutas personales ni contenido de terceros. La pantalla de consentimiento de Google debe verse en inglés; preferir un guion narrado en inglés o subtítulos en inglés. No ocultar el nombre de la aplicación ni los permisos que se están solicitando. Si Google exige demostraciones para varios clientes OAuth del mismo proyecto, mostrar el flujo real de cada uno o explicar y retirar clientes no utilizados según indicaciones de Google.

| Segmento | Demostración | English narration |
| --- | --- | --- |
| 1 | Mostrar nombre ClipForge AI, versión, portada y política aprobada en navegador. Mostrar la misma URL en la aplicación. | This is ClipForge AI, a Windows desktop creator studio. YouTube access is optional and its privacy notice is available before authorization. |
| 2 | Abrir Publicaciones → Cuentas conectadas; mostrar bloqueo antes de aceptar, leer enlaces y aceptar. | The user must accept the privacy notice before accessing YouTube features. Local editing remains available without a Google connection. |
| 3 | Conectar canal y mostrar Google OAuth, autorización real en inglés, identidad del cliente/aplicación y permiso de lectura; mostrar canal conectado y sus datos. | Read-only access identifies the user's channel and retrieves the videos and statistics needed in the publishing workspace. |
| 4 | Habilitar subida, nuevo consentimiento; seleccionar vídeo propio pequeño y miniatura de prueba, elegir Privado, revisar canal y confirmar. Mostrar progreso y resultado. | Upload access is enabled separately. The user chooses the video, thumbnail and privacy, confirms the correct channel, and starts the transfer. |
| 5 | Habilitar gestión de vídeos, mostrar consentimiento; editar título/descripción de ese mismo vídeo privado y consultar resultado. Mostrar privacidad y controles de programación sin publicar material de prueba. Si se demuestra programación real, elegir una fecha futura y cancelarla antes de finalizar. | Existing-video management allows editing metadata and scheduling without uploading the same file again. Each change is user-directed. |
| 6 | Habilitar analítica, nuevo consentimiento; abrir Estadísticas, elegir canal y período, mostrar reportes y exportación local si se desea. | Read-only analytics access provides official historical views, watch time and subscriber metrics. |
| 7 | Mostrar revocación en Cuentas conectadas, retirada de datos asociados y conservación de originales; verificar estado en Google si necesario. | Users may revoke access and remove connected-channel data from ClipForge AI. Local original files are preserved. |

Antes de enviar:
- [ ] Política definitiva aprobada, accesible por HTTPS y coincidente con la que acepta la aplicación.
- [ ] Dominio autorizado y verificable; URLs correctas en Branding.
- [ ] Proyecto correcto, tipo External y clientes de escritorio reales identificados.
- [ ] Data Access coincide con los scopes solicitados; no añadir otros innecesarios.
- [ ] Captura real de cada autorización y de todas las funciones que justifican cada permiso.
- [ ] Compartir el vídeo con un enlace de acceso para los revisores según las instrucciones de Google.
- [ ] Revisar cuidadosamente que no se exponen credenciales ni datos personales de terceros.
- [ ] Revisar los requisitos de auditoría/cuota de YouTube por separado de la verificación OAuth.
- [ ] No asumir aprobación por activar Production. Preparar y enviar la solicitud solo cuando los requisitos se cumplan y el responsable autorice el envío.
- [ ] No distribuir la beta pública hasta resolver verificación, licencias y pruebas del instalador firmado.

## Fuentes oficiales que consultar antes de presentar

- https://support.google.com/cloud/answer/13807376
- https://support.google.com/cloud/answer/15549049
- https://support.google.com/cloud/answer/15549135
- https://support.google.com/cloud/answer/13461325
- https://developers.google.com/youtube/terms/developer-policies
- https://developers.google.com/youtube/terms/api-services-terms-of-service
- https://developers.google.com/youtube/data/guides/quota_and_compliance_audits

La decisión de Google y la revisión jurídica no se sustituyen con este expediente.
