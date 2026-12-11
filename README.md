# eduardomq.github.io

Web de apoyo de [Amiiteca](https://github.com/eduardomq). No se edita aquí: la fuente vive
en la carpeta `web/` del repo de la app y se sube desde allí.

- `/.well-known/assetlinks.json`: declara que la app `io.github.eduardomq.amiiteca` puede
  abrir los enlaces de este dominio (App Links), con la huella de su clave de firma. Lleva
  también la app vieja, `com.edu.amiiteca`, mientras siga instalada en algún móvil.
- `/404.html`: GitHub Pages lo sirve para cualquier ruta que no existe, así que hace de
  página de cada amiibo compartido, `/amiiteca/a/<código>`.
- `/amiiteca/`: qué es la app. `logo.png` es el icono de la app sobre su rojo de marca
  (`#e60012`), y sirve también de vista previa al compartir un enlace.
- `/favicon.png`: el mismo icono, pequeño.
- `/viajeteca/`: qué es Viajeteca, la otra app que usa este dominio (`io.github.eduardomq.viajeteca`,
  también en `assetlinks.json`). `j.html` es la página de sus invitaciones, `/viajeteca/j#<grupo>.<token>`:
  sin la app instalada, enlaza al APK y copia la invitación, que la app ve al abrirse.
