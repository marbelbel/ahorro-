# Ahorra+ — Android 1.3.0

Aplicación Android nativa en Kotlin + Jetpack Compose, diseñada para funcionar sin conexión y guardar los datos en una base de datos Room local.

## Arquitectura

- `data/FinanceDatabase.kt`: entidades Room, DAO y base de datos.
- `data/FinanceRepository.kt`: operaciones financieras y transacciones atómicas.
- `ui/FinanceViewModel.kt`: estado observable y operaciones asíncronas.
- `MainActivity.kt`: interfaz Compose, navegación adaptativa y formularios.

## Funciones implementadas

- Panel con saldo disponible, ingresos, gastos y ahorro reservado.
- Saldo inicial configurable.
- Registro, edición, listado y eliminación de ingresos y gastos.
- Objetivos de ahorro, progreso, aportaciones y confirmación antes de eliminar.
- Historial de aportaciones integrado en movimientos.
- Al eliminar un objetivo, sus aportaciones vinculadas se eliminan y el dinero reservado vuelve al saldo disponible.
- Presupuestos mensuales por categoría y avisos visuales cuando se supera el límite.
- Resumen estadístico y distribución de gastos por categoría.
- Opción para ocultar cantidades del panel.
- Recordatorios locales con fecha, importe opcional y estado completado.
- Retos de ahorro con objetivo, progreso manual en incrementos de 5 € y estado completado.
- Exportación de movimientos CSV mediante el selector de documentos de Android.
- Copia de seguridad JSON completa (movimientos, objetivos, presupuestos, recordatorios, retos y ajustes).
- Restauración validada de copias JSON en una transacción de base de datos; se solicita confirmación porque sustituye los datos actuales.
- Protección de apertura con PIN de 4 a 8 cifras, guardado como hash PBKDF2-HMAC-SHA256 con sal aleatoria.
- Migración Room 1→2 para crear las tablas de recordatorios y retos sin borrar los datos existentes.
- Datos persistentes en Room, almacenados localmente.
- Diseño en español y navegación inferior en móvil / navegación lateral en pantallas anchas.

## Privacidad y límites de esta versión

- No solicita permisos de Internet.
- No conecta con bancos ni solicita credenciales financieras.
- La copia de seguridad automática de Android está desactivada para mantener los registros locales en el dispositivo.
- Los recordatorios se guardan y muestran dentro de la app; todavía no programan notificaciones del sistema ni alarmas en segundo plano.
- Las aportaciones no se pueden editar como un ingreso o gasto normal; se pueden eliminar desde movimientos, actualizando el objetivo. Los presupuestos se gestionan por mes natural del dispositivo y no bloquean registros que excedan el límite.

## Compilar el APK

El repositorio incluye GitHub Actions en `.github/workflows/build-apk.yml`.

1. Sube el contenido del proyecto a un repositorio GitHub.
2. Abre la pestaña **Actions**.
3. Selecciona **Compilar Ahorra+ APK**.
4. Pulsa **Run workflow**.
5. Cuando finalice correctamente, abre la ejecución y descarga el artefacto **AhorraPlus-debug-apk**.
6. Extrae `app-debug.apk` y transfiérelo al dispositivo Android para instalarlo.

El flujo compila un APK de depuración firmado con la clave de depuración generada por Android Gradle Plugin. No es una versión de publicación para Google Play.

## Requisitos de compilación

- JDK 17
- Gradle 8.9
- Android SDK Platform 35 y Build Tools 35.0.0

La versión 1.3.0 incluye cambios de código y pruebas estáticas de sintaxis Kotlin. No se ha podido ejecutar una compilación Gradle completa en el entorno de preparación porque no dispone de Android SDK ni de Gradle instalado. La compilación final debe verificarse con el flujo de GitHub Actions o en un equipo con el SDK indicado.

## Identificador

`com.ahorraplus.app`
