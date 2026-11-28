# Estado de funciones — Ahorra+ 1.3.0

## Conectado en esta versión
- Recordatorios locales: crear, listar, marcar como completados y eliminar.
- Retos de ahorro: crear, mostrar progreso, añadir 5 € al progreso y eliminar.
- CSV: selector SAF para elegir dónde guardar los movimientos.
- Copia JSON: selector SAF y serialización de todas las tablas y ajustes.
- Restauración: selector SAF, validación previa de estructura y valores, confirmación destructiva y sustitución atómica de datos mediante Room.
- PIN: creación, cambio y retirada; hash PBKDF2-HMAC-SHA256 con sal aleatoria; bloqueo de la interfaz al iniciar la actividad.
- Migración Room de versión 1 a 2.

## Limitaciones conocidas
- Los recordatorios aparecen en la app, pero aún no disparan notificaciones del sistema ni alarmas programadas.
- El PIN protege la interfaz de la app, pero no cifra la base de datos ni el archivo de copia exportado.
- La restauración reemplaza los datos actuales. Conviene crear una copia previa.
- No se ha generado APK verificado: este entorno no tiene Android SDK ni Gradle. Ejecutar el workflow de GitHub Actions para validar la compilación real.
