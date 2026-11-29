# PRISMA — Runner 3D Estilo Smash Hit

Prototipo de videojuego arcade en primera persona sobre rieles desarrollado en un único archivo autocontenido con **Three.js** y **Web Audio API**. Avanza por un túnel arquitectónico infinito, apunta con precisión y destruye obstáculos de cristal con esferas metálicas.

---

## Jugar Online y Descargar

- **Jugar en el navegador:** [https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/](https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/)
- **Descargar el juego (.zip):** [Descargar última versión](https://github.com/TU-USUARIO/NOMBRE-DEL-REPO/archive/refs/heads/main.zip)

---

## Características

- **100% Autocontenido:** Sin dependencias de compilación, modelos `.glb`, texturas externas ni archivos `.mp3`. Todo corre desde un único `index.html`.
- **Renderizado 3D:** Iluminación dinámica, niebla exponencial (`FogExp2`) y materiales translúcidos (`MeshPhysicalMaterial`) para simular cristal.
- **Audio Procedural en Tiempo Real:** Efectos metálicos de lanzamiento, rotura cristalina con ruido blanco filtrado, impactos graves y música ambiental adaptativa sintetizados mediante **Web Audio API**.
- **Física de Fractura y Colisión:** Detección continua de trayectoria y fragmentación poliédrica en tiempo real.
- **Multiplataforma:** Compatible con ratón en escritorio y controles táctiles en dispositivos móviles.

---

## Mecánicas y Controles

- **Apuntar y disparar:** Haz clic izquierdo o toca la pantalla en el punto donde quieras lanzar una esfera metálica.
- **Munición:** Comienzas con **25 esferas**. Cada disparo consume 1 esfera.
- **Cristales de recarga (Cian):** Al romperlos obtienes **+3 esferas**.
- **Racha (Combo):**
  - **5 cristales seguidos** sin fallar activan el disparo doble (**×2 esferas** por el costo de 1).
  - **10 cristales seguidos** activan el disparo triple (**×3 esferas** por el costo de 1).
  - Fallar un tiro o chocar reinicia la racha a ×1.
- **Penalización:** Chocar contra un obstáculo de cristal resta **10 esferas**. El juego termina cuando llegas a `0`.

---

## Ejecución Local

1. Descarga el repositorio o clónalo:
   ```bash
   git clone [https://github.com/TU-USUARIO/NOMBRE-DEL-REPO.git](https://github.com/TU-USUARIO/NOMBRE-DEL-REPO.git)
