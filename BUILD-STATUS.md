# Verificación de Ahorra+ 1.3.0

- Se han revisado los archivos Kotlin modificados con el parser de `kotlinc`: no se han detectado errores de sintaxis Kotlin.
- Se han comprobado manualmente las referencias de las nuevas entidades, DAO, repositorio, ViewModel y pantallas.
- No se ha ejecutado `assembleDebug`: el entorno de trabajo no tiene Android SDK ni Gradle instalados. Por tanto, no se declara que el APK esté compilado o probado en un dispositivo.
- La compilación definitiva se realiza mediante `.github/workflows/build-apk.yml` (GitHub Actions) o con JDK 17, Gradle 8.9 y Android SDK Platform 35.

Antes de distribuir, prueba la creación/restauración de copias con datos de prueba y confirma que la migración desde la base de datos 1.1 funciona en un dispositivo Android.
