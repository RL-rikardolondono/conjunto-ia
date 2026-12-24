# Conjunto-IA v3.1 — servidor reconstruido (13 nov 2026)

El servidor v3 del 8 nov se perdió (nunca se guardó en D:). Esta versión se reconstruyó desde la página publicada
(artifact G7YDZvQ3kS7GaeeVgYcfib), que ya traía la parte de servidor, y respeta exactamente las rutas que la página usa.

- `server.js`: Express + PostgreSQL (Neon). Rutas /api/* (registro, ingreso, varios conjuntos, enlaces de contraseña con Brevo,
  inscripción por código, sincronización con permisos por perfil, recibos RC- y radicados PQ- del servidor, fusión de votos de
  asamblea, Bold central, Superadministrador superadmin.conjunto@skynetgenesis.com con enlace al Gmail del dueño, avisos por correo
  de fin de prueba (3 y 1 días) y de mensualidad (días 1 y 4), revisión de pagos pendientes cada 20 min). Aviso del día 1 al 5 y cierre por pago al terminar el día 5 (402).
- `public/index.html`: la página (demo en Claude y app real en el subdominio).
- `prueba.js`: 52 pruebas automáticas con base en memoria (`npm i && npm test`). `dev.js`: prueba local en http://localhost:3101.

## Publicar
1. Repositorio GitHub privado `conjunto-ia` con estos archivos.
2. Neon (Ohio): base nueva; copiar la cadena de conexión.
3. Render (Ohio): servicio web desde el repo; variables DATABASE_URL y BREVO_API_KEY (las pega el señor). Las demás vienen en render.yaml.
4. SiteGround: CNAME `conjunto-ia` → <servicio>.onrender.com; en Render agregar el dominio conjunto-ia.skynetgenesis.com.
5. Firmador (bold-firma.php, $PLANES): conjunto-ia:p40 89000, p120 139000, p300 199000, p600 279000, extra100 40000,
   mod-asambleas 290000, mod-multas 120000, mod-mantenimiento 150000, mod-proveedores 110000, mod-importar 60000, mod-web 490000, prueba 1000.
6. bold-app-conjunto-ia.php tipo "url" (sin secreto) → https://conjunto-ia.skynetgenesis.com/api/bold/aplicar.
7. Superadministrador: «Acceso SkyNet Genesis» › «Primera vez u olvidó su contraseña» (el enlace llega al Gmail del dueño).
8. Pago de prueba de $1.000 desde el panel del Superadministrador.

## v3.6 — Revisión ECC (24 dic 2026)
Seguridad y fallas silenciosas (security-reviewer, silent-failure-hunter, database-reviewer). Corregido:
- Un admin ya no puede entrar a otro conjunto cambiando su correo; para saltar entre conjuntos hace falta la misma contraseña.
- Ids y textos sin código escondido (comillas), avisos de residentes solo a la administración, nadie se marca «super» ni «demo».
- Pago de Bold aplicado una sola vez aunque lleguen avisos simultáneos (candado + reserva en la tabla pagos).
- Datos del conjunto, votos y aprobaciones ya no se pisan (candados por registro); al aprobar no se cambia valor ni unidad.
- Clave nueva vale en todos los conjuntos de la persona y cierra sus otras sesiones; enlaces de un solo uso atómicos.
- Avisos por correo: solo se marcan si salieron, por rangos de días, sin duplicados; cron que no oculta fallas.
- Tiempos límite con Brevo y la central de pagos; certificado de Neon verificado; el servidor no se cae si Neon corta una conexión.
- Límites por conexión en ingreso, cuerpos de 1 MB fuera de /api/sync, cabeceras HSTS y anti-marco, índices.
- Página: cambios rechazados vuelven a como están en el servidor, errores visibles, CSV sin fórmulas, sesión no se cierra por caídas pasajeras.
Despliegue (Azure skynet-apps, servicio skynet-conjunto, puerto 3124): git pull en /opt/skynet/conjunto y reiniciar el servicio.
Si Neon no acepta el certificado, poner PG_SSL_SIN_VERIFICAR=1 en /opt/skynet/env (solo como salida de emergencia).
