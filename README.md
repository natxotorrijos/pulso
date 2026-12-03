# Pulso · piloto

App de bienestar emocional para el profesorado y el PAS del Colegio Calasancio (Zaragoza). Versión de piloto, conectada a Firebase.

- `index.html`: la app del personal. Pide código de centro y consentimiento expreso (el estado emocional puede considerarse dato de salud). El historial se queda en el móvil; a Firebase solo llegan respuestas sueltas, sin usuario ni día exacto.
- `panel-clt.html`: panel del Consejo Local de Titularidad. Entrada con cuenta de Google; solo leen los correos que figuran en las reglas.
- `firestore.rules`: reglas de seguridad de la base de datos (se pegan en la consola de Firebase).
- Proyecto de Firebase: `pulso-calasancio` (Firestore en europe-southwest1, Madrid).

Publicar: Settings → Pages → Source: rama `main`, carpeta `/ (root)`.
