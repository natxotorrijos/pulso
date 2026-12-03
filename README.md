# Pulso · borrador

Prototipo de la app de bienestar emocional para el profesorado y el PAS del Colegio Calasancio (Zaragoza).

- `index.html`: la app para el personal. Para crear una cuenta hace falta el código de centro (se reparte en el claustro y en la reunión del PAS). Los datos se guardan solo en el navegador de cada dispositivo; no hay servidor.
- `panel-clt.html`: panel del Consejo Local de Titularidad (solo para el CLT), con datos simulados. Su contenido va cifrado (AES-GCM con clave derivada de la contraseña, PBKDF2-SHA256, 310 000 iteraciones): sin la contraseña no se puede leer, ni mirando el código.

Es un borrador para enseñar y comentar. No usar con datos reales hasta la validación del DPD y de la representación del personal.

Publicar: Settings → Pages → Source: rama `main`, carpeta `/ (root)`.
