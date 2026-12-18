# Coldowns

Mod cliente para Minecraft Java 1.21.11 + Fabric, pensado para mostrar los cooldowns de habilidades de Valterion.net.

## Estado actual

Esta es la base del proyecto: configuración de Gradle, metadatos de Fabric y punto de entrada del cliente. **Todavía no implementa el detector de habilidades ni el HUD final**, y aún no se ha compilado ni probado dentro de Minecraft.

## Requisitos

- Minecraft Java Edition 1.21.11.
- Java JDK 21.
- IntelliJ IDEA Community (recomendado).
- Fabric Loader y Fabric API para 1.21.11.

## Abrir el proyecto

1. Descargá o cloná este repositorio desde GitHub.
2. Abrí IntelliJ IDEA y elegí **Open**; seleccioná la carpeta `Coldowns`.
3. Cuando IntelliJ pregunte, importá/sincronizá el proyecto como proyecto Gradle.
4. En la configuración de Gradle de IntelliJ, elegí **Gradle JVM: Java 21**.
5. Esperá a que Gradle descargue Minecraft, Fabric Loom y las dependencias.
6. Para generar el mod, ejecutá la tarea Gradle `build`.
7. El archivo compilado, si la compilación termina correctamente, aparecerá en `build/libs/`.

## Próximas partes del mod

- HUD vertical minimalista con barra de progreso, contador y estado READY.
- Asociación de habilidades por nombre exacto configurable.
- Cooldowns compartidos entre armas que tengan el mismo nombre de habilidad.
- Menú para agregar/eliminar habilidades, cambiar colores, tamaño y posición.
- Tecla configurable para abrir/cerrar la configuración.

## Nota

El proyecto usa los nombres oficiales de Mojang para Minecraft 1.21.11. Para esta versión Fabric indica que hay que usar Mojang mappings.
