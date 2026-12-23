# Zombie Apocalypse 1.0.0 - Plátanos Estudios

**Estado: código sin compilar ni probar en el juego.** Este .zip NO se pone en `mods`; primero hay que compilarlo.

## Compilar en GitHub
1. Crea un repositorio y sube todo el contenido de esta carpeta (descomprimida).
2. Comprueba que exista `.github/workflows/build.yml` (carpeta oculta; si falta, créala con "Add file > Create new file").
3. Actions > build > descarga `mod-jar`. Si falla, copia el error.

En PC con JDK 25: `gradlew build`; el .jar queda en `build/libs/`.

## Instalar
Minecraft 1.21.1 + Fabric Loader + Fabric API para 1.21.1. En `mods`: Fabric API y `zombieapoc-1.0.0.jar` (no el de `-sources`).

## Jugar
- Clic derecho dispara; R recarga; agacharse mejora la puntería.
- Limpieza/reparación: kit en una mano y arma en la otra.
- Agua sucia: cubo de agua + 3 botellas; se purifica en el horno.
- Infección: 30 % por golpe; transformación a los 15 min; antídoto solo antes del min 10.
- Hordas de noche, cada 5 min aprox.
- Comandos (operador): `/infeccion 590`, `/horda`.
- Intro: aparece al abrir el juego; clic o tecla para saltarla. Logo: `assets/zombieapoc/textures/gui/logo.png`.

## Lista de pruebas
Intro y menú; cada arma (disparo, recarga, sonido, modelo); suciedad, atasco y limpieza; las 3 etapas de infección y la muerte; horda; sed; recetas; barricada y alambre.

## Limitaciones
Sin animaciones propias de arma (solo retroceso de cámara), sin mira con zoom, sin interfaz gráfica propia (texto sobre la barra). Los zombis no rompen bloques.
