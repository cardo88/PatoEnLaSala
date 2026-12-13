# LEARNING_LOG

Registro de la prueba de realidad aumentada (patito de goma, WebAR con model-viewer).
Objetivo: medir con honestidad la curva de aprendizaje de AR para una persona con experiencia en infraestructura/DevOps y sin experiencia previa en AR ni 3D.

Restricciones: todo gratuito, sin cuenta de desarrollador de Apple, sin tiendas de apps, sin instalar apps en el celular.

Entorno: macOS, VS Code 1.149.0, Git 2.54.0, iPhone 17 + Android.

---

## Justificación de la tecnología elegida

Las decisiones de por qué se eligió cada tecnología, antes del paso 1, por análisis y discusión de criterios, no por comparación empírica: en esta prueba solo se ejecutaron WebAR con model-viewer y AR.js. El desarrollo nativo y Unity se descartaron por criterios, sin probarlos.

### Requisitos que condicionaron la decisión

1. Costo cero: se requiere no gastar dinero, por lo que no se admiten cuentas de pago, tiendas de apps ni servicios pagos.
2. Multiplataforma: debe funcionar en iPhone y en Android, porque los usuarios finales no comparten dispositivo.
3. Sin instalación: abrir un enlace o escanear un QR, sin app ni pasar por tiendas.
4. Sin cuenta de desarrollador de Apple.
5. Sin experiencia previa en AR ni en 3D del autor.
6. Despliegue simple, con pocos pasos y herramientas conocidas (Git, terminal, VS Code).

### Alternativas consideradas

| Alternativa | Ventajas | Resolución |
|---|---|---|
| Nativo iOS (Xcode, Swift, RealityKit sobre ARKit) | Máximo control; integración directa con el hardware del iPhone | Descartada. Solo iPhone; distribuir a terceros exige cuenta de desarrollador de Apple, incompatible con costo cero; requiere Xcode; no cubre Android. |
| Unity con AR Foundation | Multiplataforma; plan personal gratuito; más control | Descartada para esta etapa. Publicar en tiendas tiene costo y reintroduce el problema de cuentas; mayor peso y curva; requiere instalar una app. A reevaluar si se exige funciones que el navegador no ofrece. |
| WebAR (navegador) | Gratis; un solo código para ambas plataformas; sin instalación; hosting gratuito | Elegida. |

Nota: las afirmaciones sobre costos de Unity y de las tiendas provienen del análisis inicial y no se volvieron a verificar en fuentes oficiales durante la prueba.

### Decisiones dentro de WebAR

| Componente | Elegido | Motivo | Alternativas y observaciones |
|---|---|---|---|
| Colocar el objeto sobre una superficie | model-viewer 4.4.0 (Google), versión fija desde CDN | Gratuito; un solo elemento HTML; usa Scene Viewer o WebXR en Android y Quick Look en iPhone; genera el USDZ al vuelo, por lo que no hace falta aportarlo (verificado en `docs.json` oficial). | Funcionó a la primera en iPhone y Android sin cambios posteriores (paso 6). |
| Anclar el objeto a un marcador | AR.js 3.4.8 + A-Frame 1.6.0 | model-viewer no soporta marcadores (cero resultados para "marker", "anchor", "fiducial" e "image tracking" en su documentación oficial). AR.js: licencia MIT, mantenido (último push junio 2026), marcador "Hiro" sin preparación previa. | MindAR (imagen arbitraria compilada a `.mind`) descartado por mantenimiento: última versión en enero 2024. No se probó. Costo de esta decisión: paso 8. |
| Hosting y HTTPS | GitHub Pages (repo público) | Gratuito; HTTPS forzado (`https_enforced: true`); el GLB se sirve con CORS `*`. HTTPS es requisito para usar la cámara y la AR en el celular. | No se pudo confirmar en la documentación de GitHub el requisito de plan (repos públicos en cuenta gratuita); se creó público. |
| Desarrollo local | VS Code + Live Server 5.7.10 | Gratuito; recarga en vivo. | Para probar en el celular hace falta la URL pública con HTTPS; Live Server local no alcanza. |
| Modelo 3D | "Duck" de Khronos glTF-Sample-Assets, GLB | GLB válido (glTF 2.0, sin extensiones requeridas); licencia legible en el texto original; formato que usan ambos sistemas. | Licencia SCEA Shared Source 1.0 (no es CC0 ni MIT). Las alternativas CC0 halladas no venían en GLB o exigían cuenta. |
| Versiones | Fijadas (model-viewer 4.4.0, AR.js 3.4.8, A-Frame 1.6.0) | Reproducibilidad; los README apuntan a `master`, `dev` o placeholders. | Compatibilidad con A-Frame 1.8.0 no confirmada. |

### Compromisos asumidos

- Menos control que nativo o Unity: las interacciones complejas, los anclajes persistentes y la detección avanzada son más limitados en el navegador.
- Comportamiento distinto por plataforma: iOS usa Quick Look y Android usa Scene Viewer o WebXR; el desarrollador no controla esas interfaces.
- Dependencia de librerías de terceros con mantenimiento variable: AR.js presentó dos defectos independientes en celulares reales (paso 8).
- El anclaje por marcador exige imprimir o mostrar el marcador.

### Qué confirmó y qué no confirmó la prueba

- Confirmó: es viable lograr AR en iPhone y Android con costo cero y sin instalar apps; la colocación sobre superficie con model-viewer fue de minutos.
- No confirmó: que WebAR alcance para los requisitos funcionales del proyecto (no se evaluaron aquí); la comparación real contra Unity o nativo (no se probaron); la estabilidad del seguimiento por marcador en condiciones variables.

### Para citar en proyecto

Presentar la elección como una decisión por criterios (costo, plataformas, distribución sin tiendas, curva de aprendizaje), respaldada por una prueba de viabilidad, y no como un resultado de comparación experimental entre tecnologías. Los hallazgos de dificultad que acompañan esta decisión están en el paso 8 y en el resumen final.

---

## Paso 1 - Carpeta del proyecto, repo Git y Live Server

- Fecha: 2026-12-10
- Tiempo aproximado: 30 segundos de trabajo propio del autor (verificación y confirmación). La instalación y la configuración las ejecutó el asistente.
- Qué se hizo:
  - Carpeta `PatoEnLaSala` (ya existía vacía).
  - `git init -b main` + `.gitignore` con `.DS_Store`.
  - Extensión `ritwickdey.LiveServer` v5.7.10 instalada con `code --install-extension`.
- Fricciones o errores:
  - Ninguno bloqueante. Ruido de la CLI: `DeprecationWarning: url.parse()` al instalar (inocuo, proviene de VS Code).
  - Documentación: ni el README ni el Marketplace de Live Server citan el comando `code --install-extension`; solo `ext install ritwickdey.liveserver` desde Ctrl+P. El comando de CLI se infirió y se verificó en ejecución.
  - Documentación: el puerto por defecto no figura en el README; está en un archivo aparte (docs/settings.md).
  - La sección "What's new" del README quedó desactualizada (llega a 5.6.1); la última versión es 5.7.10.
- Conocimiento previo necesario: Git básico, uso de terminal, CLI de VS Code (`code`). Nada de AR/3D.
- Fricciones reportadas por el autor: ninguna.
- Dificultad respecto de lo esperado: más fácil de lo esperado. Paso de configuración de entorno, sin componente de AR/3D.

## Paso 2 - index.html mínimo y primera prueba con Live Server

- Fecha: 2026-12-10
- Tiempo aproximado: 30 segundos de trabajo propio del autor. El asistente verificó la documentación y escribió el archivo.
- Qué se hizo:
  - `index.html` con model-viewer 4.4.0 (última versión en npm, publicada el 2026-10-09) cargado desde el CDN de Google con la versión fija. Sin modelo 3D.
  - Prueba de Live Server (puerto 5500, host 127.0.0.1 según su documentación) y de recarga en vivo: el autor editó el `<h1>` ("Pato en la sala" a "Pato en la mesa").
- Fricciones o errores:
  - Ninguna reportada por el autor.
  - Documentación: modelviewer.dev se renderiza con JavaScript y una lectura automática de las páginas devolvió contenido casi vacío. El tag del CDN y la versión se verificaron con el registro de npm, una consulta directa al CDN (HTTP 200) y el HTML crudo de modelviewer.dev. El README del paquete deja la versión como placeholder.
  - Documentación: no menciona requisitos de HTTPS ni de servidor local para cargar modelos. Se verifica empíricamente en pasos posteriores.
- Conocimiento previo necesario: HTML básico, módulos ES (`type="module"`), abrir una página desde un servidor local. Nada de AR/3D todavía.
- Dificultad respecto de lo esperado: más fácil de lo esperado. Sigue siendo un paso de configuración, sin componente de AR/3D.

## Paso 3 - Modelo 3D gratuito y verificación de licencia

- Fecha: 2026-12-10
- Tiempo aproximado: 30 segundos de trabajo propio del autor. El asistente investigó la licencia, descargó y validó el archivo.
- Qué se hizo:
  - Modelo elegido: "Duck" de Khronos glTF-Sample-Assets (commit e124e8d), GLB de 120484 bytes. Licencia SCEA Shared Source License 1.0 (copyright 2006, Sony). Leída en el texto original, no de memoria.
  - Validación del archivo: GLB glTF 2.0 válido, una malla, un material, una textura PNG embebida, sin extensiones requeridas (sin Draco).
  - Copia en `models/` con la licencia textual y un `README.md` de procedencia (fuente, commit, SHA-256, modificaciones: ninguna).
- Fricciones o errores:
  - Ninguna reportada por el autor.
  - Búsqueda de alternativas CC0: la única encontrada (OpenGameArt) viene en `.blend`, no en GLB. Los sitios comerciales (CGTrader y similares) exigen cuenta y tienen licencias propias.
  - La licencia SCEA no es una licencia abierta estándar (no es CC0/MIT). Distingue redistribución "en forma de objeto" y "en forma de fuente", y no es claro cuál aplica a un GLB publicado en GitHub. Se mitigó incluyendo el texto de la licencia junto al archivo.
- Conocimiento previo necesario: leer una licencia, formato glTF/GLB a nivel conceptual (binario, texturas embebidas, extensiones). Se requirió criterio para validar el GLB antes de usarlo; fue el primer contacto con 3D.
- Dificultad respecto de lo esperado: más fácil de lo esperado para el autor, porque el modelo y su licencia ya estaban resueltos. La dificultad real fue la licencia (requisito legal), no la parte técnica.

## Paso 4 - Mostrar el pato con model-viewer (escritorio)

- Fecha: 2026-12-10
- Tiempo aproximado: 30 segundos de trabajo propio del autor (mover el servidor y mirar el resultado). El asistente verificó la documentación y escribió el HTML.
- Qué se hizo:
  - `index.html` con el elemento `<model-viewer>` apuntando a `models/Duck.glb`, atributos `ar`, `ar-modes="webxr scene-viewer quick-look"`, `camera-controls`, `touch-action="pan-y"`, `shadow-intensity="1"`.
  - Verificado en la documentación oficial (`modelviewer.dev/data/docs.json`): no hace falta aportar un USDZ para iOS; model-viewer lo genera al vuelo cuando se usa `quick-look` sin `ios-src` (sin soporte de animaciones, el pato no tiene).
  - Cálculo del tamaño real del modelo: aproximadamente 1,65 x 1,54 x 1,15 m. En AR se espera que aparezca del tamaño de una persona. Corrección pendiente, a medir en el teléfono.
- Fricciones o errores:
  - Ninguna técnica.
  - Fricción conceptual (reportada por el autor): el vocabulario propio de AR/3D no resultó comprensible: USDZ, GLB/glTF, `ar-modes`, `ios-src`, Quick Look, `camera-controls`, Scene Viewer, WebXR. El paso técnico fue trivial; la comprensión de lo que se estaba haciendo, no. Con una explicación escrita y breve se resolvió.
  - Documentación: las páginas de modelviewer.dev se generan con JavaScript, y el contenido útil se obtuvo del archivo `docs.json` que alimenta el sitio, no de las páginas.
- Conocimiento previo necesario: HTML básico y, sin haberlo tenido, el vocabulario de AR/3D. Ejecutar el paso no exigió entender los términos, pero diagnosticar un fallo posterior sí lo exigirá.
- Dificultad respecto de lo esperado: ejecución más fácil de lo esperado. Hallazgo: la barrera de entrada de WebAR está en el vocabulario y en las diferencias entre plataformas (iOS y Android usan mecanismos distintos), no en la escritura de código.

## Paso 5 - Publicación en GitHub Pages

- Fecha: 2026-12-10
- Tiempo aproximado: 30 segundos de trabajo propio del autor. Despliegue en sí: unos 20 segundos desde la activación hasta el primer 200.
- Qué se hizo:
  - `LEARNING_LOG.md` agregado a `.gitignore` (más adelante se retiró del `.gitignore` y se publicó en el repo). `.nojekyll` agregado.
  - Commit inicial, repo público `cardo88/PatoEnLaSala` creado con `gh`, push a `main`.
  - Pages activado por API (`POST /repos/{owner}/{repo}/pages`, fuente `main` + `/`), verificada contra la especificación OpenAPI oficial. `https_enforced: true`.
  - Verificación desde terminal: `index.html` 200, `Duck.glb` 200 (`model/gltf-binary`, CORS `*`), SHA-256 idéntico al original, `http://` redirige 301 a `https://`.
- Fricciones o errores:
  - Primer push rechazado: `GH007: Your push would publish a private email address`. El commit usó el email real y la cuenta tiene la protección de email privado activada. Solución: email `noreply` de GitHub solo en la configuración local del repo, y reescritura del commit local (aún sin publicar).
  - Documentación de GitHub Pages: el texto fuente de la documentación omite el requisito de plan (repos públicos en cuenta gratuita); no se pudo confirmar ahí. Se creó el repo público de todas formas.
- Conocimiento previo necesario: Git, `gh` CLI, noción de GitHub Pages y de HTTPS. Para la identidad del commit hizo falta saber cómo funciona el email privado de GitHub.
- Dificultad respecto de lo esperado: más fácil de lo esperado según el autor (sin fricciones reportadas por él). La única fricción real fue la del email privado, resuelta por el asistente.

## Paso 6 - Prueba en dispositivo real (AR)

- Fecha: 2026-12-10
- Tiempo aproximado: 30 segundos de trabajo propio del autor.
- Qué se hizo: el autor abrió la URL pública (`https://cardo88.github.io/PatoEnLaSala/`) desde el celular, tocó el botón de AR, colocó el pato en su sala y lo dimensionó a gusto.
- Resultado: la prueba de AR funcionó a la primera, sin cambios de código ni de configuración posteriores a la publicación.
- Hallazgo sobre el tamaño: se había calculado que el modelo mide aproximadamente 1,65 x 1,54 x 1,15 m. Confirmado en la prueba: el pato apareció "grandísimo". El visor de AR permitió al autor achicarlo con los dedos y colocarlo, por lo que no hizo falta corregir el tamaño en el código. El predictor (cálculo de la caja del modelo) acertó.
- Dispositivos probados: iPhone con Safari (Quick Look) y Android con Edge. En Android no se registró qué mecanismo se activó (Scene Viewer o WebXR); queda sin determinar.
- Fricciones o errores: ninguna reportada por el autor.
- Conocimiento previo necesario: ninguno adicional para ejecutar la prueba.
- Dificultad respecto de lo esperado: más fácil de lo esperado.

## Paso 7 - Marcador con AR.js (etapa 2: pato anclado a un marcador)

- Fecha: 2026-12-10
- Tiempo aproximado: 2 minutos de trabajo propio del autor.
- Motivación: poder fijar el pato siempre en el mismo lugar (el marcador define la posición) y resolver el tamaño excesivo del modelo mediante una escala fija en código.
- Qué se hizo:
  - Se verificó que model-viewer no soporta marcadores: la búsqueda de "marker", "anchor", "fiducial" e "image tracking" en su documentación oficial (`docs.json`) dio cero resultados. Quick Look y Scene Viewer ubican el objeto sobre superficies detectadas, no sobre imágenes. Se necesitó otra librería y una página aparte.
  - Opciones evaluadas: AR.js + A-Frame (marcador fiducial "Hiro", sin preparación) y MindAR (imagen arbitraria compilada a `.mind`; última versión en enero 2024). Se eligió AR.js 3.4.8 (MIT, mantenido: último push junio 2026).
  - `marker.html` con A-Frame 1.6.0 (la versión del README de AR.js; la compatibilidad con 1.8.0 no está confirmada), `<a-marker preset="hiro">` y `gltf-model="url(models/Duck.glb)"`, escala 0.4 (estimada).
  - Prueba local en la Mac con Live Server y la webcam: el marcador se mostró desde un celular y el pato apareció anclado a él.
- Resultado: funcionó a la primera. El pato sigue al marcador y desaparece al sacarlo del cuadro.
- Fricciones o errores:
  - Confusión de orientación: con el marcador en el celular sostenido en vertical, el pato aparecía "acostado". Se verificó en los ejemplos oficiales de AR.js (objetos en `position="0 0.5 0"` sin rotación) que el eje Y del marcador es la normal a la imagen. Con el marcador horizontal, el pato aparece parado. Comportamiento correcto, no un error de código.
  - Documentación: el README de AR.js usa en sus ejemplos URLs de `raw.githack.com` apuntando a `master`, sin versión fija, y menciona un proxy CORS que no aplica cuando el modelo está en el mismo servidor.
- Conocimiento previo necesario: sistemas de coordenadas 3D (qué eje es "arriba" respecto del marcador), distinción entre seguimiento por marcador y por superficie detectada. Sin esa noción, el comportamiento parece un error.
- Dificultad respecto de lo esperado: más fácil de lo esperado en la ejecución; el único punto conceptual fue la orientación de los ejes.

## Paso 8 - Publicación de la página de marcador y diagnóstico en celulares

- Fecha: 2026-12-10 a 2026-12-13 (el diagnóstico se retomó tres días después).
- Tiempo aproximado: unos 20 minutos de trabajo propio del autor (estimación del autor). El diagnóstico fue iterativo: 5 ciclos de publicar, probar en dos celulares y leer resultados.
- Punto de partida: `marker.html` funcionaba en la Mac (Live Server y GitHub Pages, con webcam). En los celulares no funcionó, en ninguno de los dos.
- Síntomas iniciales:
  - iPhone (Safari): pide permiso de cámara, luego página blanca con un botón de play que no responde.
  - Android (Edge): pide permiso de cámara, zoom exagerado, baja calidad, el marcador no dispara nada.
- Proceso de diagnóstico, en orden:
  1. Se probó el ejemplo oficial de AR.js como control. Resultó inservible: no desactiva el botón VR de A-Frame (fuerza horizontal y deja la pantalla en negro) y usa otras versiones (A-Frame 1.3.0 + AR.js `dev`) que el README (A-Frame 1.6.0 + `master`).
  2. `camtest.html` (60 líneas, sin librerías): en ambos celulares la cámara entregó imagen y reprodujo (`play() OK, paused=false`). Descartó permisos, navegador y hardware; el problema estaba en AR.js.
  3. `marker-debug.html`: panel en pantalla con consola, eventos y estado de `<video>` y `<canvas>`. Evidencia: el video quedaba conectado pero pausado en ambos celulares (iPhone `0x0 ready=0`; Android `480x640 ready=4`), con igual resultado en A-Frame 1.6.0 y 1.3.0. Sin errores en consola.
  4. Lectura del código de AR.js 3.4.8: el `<video>` se crea con `setAttribute('muted','')`, que no activa `video.muted`; los navegadores móviles bloquean el autoplay sin silencio real. El respaldo de la librería (reproducir al primer toque) usa `this` dentro de un listener, que apunta a `<body>`, por lo que no hace nada. Causa 1.
  5. Parche (forzar `muted = true` + `play()`): resolvió el iPhone. Android seguía fallando.
  6. En Android el panel mostraba ventana de 1440 px sobre una pantalla de 360 px (exactamente 4 veces, el piso de zoom 0,25) y un canvas de hasta 10137x7602 px. Hipótesis: Chrome reduce el zoom para que entre el video de 640 px, AR.js agranda video y canvas para cubrir la ventana mayor, y el ciclo continúa hasta saturar la memoria (en vista de escritorio el navegador se cerraba). Se bloqueó la escala con `minimum-scale=1, maximum-scale=1, user-scalable=no` y `html, body { width/height: 100%; overflow: hidden }`. Causa 2 confirmada en dispositivo. Los dos arreglos se trasladaron a `marker.html`.
- Resultado: funciona en iPhone (Safari) y en Android (Chrome). Verificado por el autor también en `marker.html` (la página final, sin panel de depuración): "funciona de maravilla". Edge en Android se descartó como navegador de prueba por decisión del autor (Chrome es el más usado); en Edge el comportamiento era el mismo.
- Fricciones o errores:
  - Dos defectos independientes en la librería y en la configuración de página, que se enmascaraban entre sí: había que resolver el primero para ver el segundo en el iPhone, y el segundo es específico de Android.
  - Los síntomas visibles (pantalla blanca, zoom) no apuntaban a la causa. Ninguno produjo un mensaje de error: la librería informaba éxito (`camera-init`, `ARToolkit initialized`).
  - Sin herramientas de depuración remota (Safari Web Inspector con cable, `edge://inspect`), fue necesario construir un panel de depuración dentro de la página y pedir capturas de pantalla.
  - Documentación de AR.js inconsistente: el README, el sitio de ejemplos y la documentación proponen versiones distintas de A-Frame y de la librería (`master`, `dev`, 3.4.7, 3.4.8), y el ejemplo oficial en vivo no funciona en los celulares probados. Issues abiertos desde 2023 sobre video estirado en Android.
  - Un error de proceso del asistente: el primer commit usó el email real y GitHub lo rechazó (paso 5).
- Conocimiento previo necesario: política de autoplay de los navegadores móviles (silencio real y `playsinline`), modelo de viewport móvil (layout viewport, zoom mínimo, `meta viewport`), lectura de código minificado, diferencia entre contexto seguro (HTTPS) y localhost, lectura de logs en pantalla. Ninguno de estos es conocimiento de AR propiamente dicho; son conocimientos de web móvil.
- Dificultad respecto de lo esperado: mucho más difícil que los pasos 1 a 7, y es el hallazgo central de la prueba. Lo que había funcionado en una Mac sin ninguna fricción requirió varias horas-persona de diagnóstico para llegar a funcionar en teléfonos reales.


---

# Resumen final: evaluación de la curva de aprendizaje

Prueba mínima de realidad aumentada web (un patito de goma sobre una mesa), realizada por una persona con experiencia en infraestructura y DevOps (Git, terminal, CI/CD) y sin experiencia previa en AR ni en 3D, con restricción de costo cero (sin cuenta de desarrollador de Apple, sin tiendas de apps, sin instalar nada en el celular). Entorno: macOS, VS Code, iPhone 17 (Safari), Android (Chrome; Edge también probado). Fechas: 2026-12-10 a 2026-12-13.

## Resultado

Se lograron dos variantes funcionando en ambas plataformas, publicadas por HTTPS en GitHub Pages, sin instalar ninguna app:

| Variante | Tecnología | iPhone | Android | Qué hace |
|---|---|---|---|---|
| `index.html` | model-viewer 4.4.0 (Google) | Quick Look | Chrome/Edge (mecanismo no registrado) | Coloca el pato en el espacio real sobre una superficie; el usuario lo mueve y lo escala. |
| `marker.html` | AR.js 3.4.8 + A-Frame 1.6.0 | Safari | Chrome | El pato queda anclado a un marcador impreso o en pantalla, siempre en el mismo lugar, con tamaño fijado en código. |

## Tiempo

Tiempo de trabajo propio del autor, tal como lo informó:

| Paso | Descripción | Tiempo |
|---|---|---|
| 1 | Carpeta, Git y Live Server | 30 s |
| 2 | `index.html` mínimo y Live Server | 30 s |
| 3 | Modelo 3D y licencia | 30 s |
| 4 | Mostrar el modelo con model-viewer | 30 s |
| 5 | Publicación en GitHub Pages | 30 s |
| 6 | Prueba en iPhone y Android | 30 s |
| 7 | Marcador con AR.js (prueba en la Mac) | 2 min |
| 8 | Publicación y diagnóstico en celulares | 20 min |
| **Total** | | **aprox. 25 min** |

Los pasos 1 a 7 sumaron unos 5 minutos; el paso 8 concentró cerca del 80 % del tiempo total.

Advertencias sobre estos números, necesarias para citarlos con honestidad:
- Son tiempos del autor ejecutando y verificando. No incluyen el trabajo de un asistente de IA que, en cada paso, verificó la documentación vigente, evaluó la licencia del modelo, escribió el código, leyó el código fuente minificado de la librería para encontrar las causas del paso 8 y preparó las páginas de diagnóstico. Ese esfuerzo no se midió. Sin asistencia, las búsquedas de documentación, la elección y validación del modelo, y sobre todo el diagnóstico del paso 8, habrían llevado considerablemente más tiempo; cuánto más, no se puede afirmar con estos datos.
- Los tiempos de espera (despliegue de GitHub Pages, unos 20 segundos por publicación) no están incluidos; el diagnóstico del paso 8 abarcó tres días de calendario.
- Es un único participante y una única repetición. No permite estimar una distribución.

## Evaluación: dónde estuvo la dificultad

La curva fue asimétrica. Mostrar un modelo 3D en AR con model-viewer fue casi trivial: unas pocas líneas de HTML, un archivo GLB y un servidor HTTPS. El autor lo calificó como "demasiado fácil" en cada uno de los pasos 1 a 7. La dificultad apareció en un solo lugar, al llevar la variante con marcador a celulares reales, y no vino de la AR en sí.

Principales obstáculos, en orden de impacto:

1. **Dos defectos independientes, sin mensajes de error, que se enmascaraban.** (a) AR.js 3.4.8 crea el video de la cámara con `setAttribute('muted','')`, que no silencia el video; los navegadores móviles bloquean entonces el autoplay y el video queda pausado. El mecanismo de respaldo de la librería (reproducir al primer toque) está roto porque usa `this` dentro de un listener. (b) En Android, Chrome reducía el zoom de la página para que entrara el video de 640 px y la librería agrandaba video y canvas para cubrir la ventana mayor, en un ciclo que llegaba a canvas de más de 10000 px y hacía crashear el navegador. En ambos casos la librería reportaba éxito. Los síntomas visibles (pantalla blanca con un botón de play, zoom exagerado) no apuntaban a la causa.
2. **Funcionaba en la Mac y no en los teléfonos.** La prueba de escritorio dio una falsa sensación de avance. Cámara, autoplay y viewport se comportan distinto en móvil.
3. **Falta de herramientas de depuración en el teléfono.** Sin cable ni inspector remoto, hubo que construir una página de diagnóstico con un panel en pantalla (consola, eventos, estado de video y canvas) y trabajar con capturas de pantalla.
4. **Documentación inconsistente.** El README, el sitio de documentación y los ejemplos de AR.js proponen versiones distintas de la librería y de A-Frame; el ejemplo oficial en vivo no funcionó en los celulares probados, de modo que no sirvió como control. Hay issues abiertos desde 2023 sobre video estirado en Android. Las páginas de model-viewer se generan con JavaScript y una lectura automática devolvió contenido vacío; los datos se obtuvieron del archivo que alimenta el sitio.
5. **Vocabulario propio de AR/3D** (GLB/glTF, USDZ, Quick Look, Scene Viewer, WebXR, `ar-modes`). El autor no pudo seguir los términos en el paso 4. Se resolvió con una explicación escrita, pero indica que el dominio tiene una barrera conceptual de entrada separada de la técnica.
6. **Licencia del modelo.** Elegir un modelo gratuito exigió leer la licencia (SCEA Shared Source, no es CC0 ni MIT) y decidir cómo cumplirla. Las alternativas CC0 no venían en GLB o exigían cuenta.
7. **Fricciones de infraestructura ajenas a la AR**, como el rechazo del primer push por la protección de email privado de GitHub (paso 5).

## Conocimiento previo que hizo falta

- Del perfil del autor, y suficiente para los pasos 1 a 7: Git, terminal, CLI de VS Code, conceptos de HTTPS y de despliegue estático.
- No cubierto por ese perfil y necesario en el paso 8: política de autoplay de navegadores móviles, modelo de viewport móvil (`meta viewport`, zoom mínimo), lectura de código JavaScript minificado y diagnóstico sobre dispositivos físicos. Son conocimientos de web móvil, no de AR.
- Conocimiento de AR/3D propiamente dicho: poco en la variante de model-viewer (nociones de formato GLB y de escala del modelo); algo más en la de marcador (sistema de ejes: el eje Y del marcador es su normal, por lo que con el marcador vertical el pato "se acuesta").

## Qué se podría haber hecho más simple

- **Quedarse con model-viewer** si el requisito es solo ver el objeto en el espacio real: funcionó a la primera en ambas plataformas, sin parches. El costo del paso 8 se paga únicamente por querer un anclaje a un marcador.
- **Probar en celulares reales desde el principio** (en cuanto existió la URL de HTTPS), antes de afinar la escena en el escritorio.
- **Comenzar el diagnóstico con una página de cámara mínima** (`camtest.html`) en lugar de usar el ejemplo oficial como control; separó en una sola prueba "la cámara llega al navegador" de "la librería falla".
- **Incorporar desde el inicio un panel de depuración en pantalla** y, si hay un Mac, usar el inspector remoto de Safari con cable.
- **Fijar versiones exactas** de librerías y leer el código de la versión fijada antes de confiar en un README que apunta a `master`.
- **Aplicar de entrada** el viewport con escala bloqueada, `html/body` al 100 % con `overflow: hidden`, y un video silenciado con `playsinline` en cualquier página con cámara en móvil.
- **Evaluar otras librerías de seguimiento** si se necesitara algo más sólido; no se probaron alternativas (por ejemplo MindAR) más allá de leer su documentación.

## Limitaciones de esta evidencia

- Un solo participante, un solo modelo 3D, un solo marcador (Hiro, mostrado en una pantalla), dos teléfonos.
- En Android no se registró si model-viewer usó Scene Viewer o WebXR.
- No se midió la estabilidad del seguimiento por marcador (parpadeos, pérdida con poca luz o con el marcador inclinado) ni la calibración de la escala del pato (se usó 0,4 por estimación).
- El diagnóstico del paso 8 se apoyó en lectura de código y en capturas de pantalla; la causa de Android (zoom mínimo de Chrome) se confirmó por el efecto del arreglo, no con una medición directa independiente.
- Un asistente de IA hizo gran parte de la verificación de documentación y del diagnóstico; los tiempos aquí no reflejan una persona trabajando sola.

## Conclusión

Para una persona con perfil de infraestructura y sin experiencia en AR, el costo de llegar a una primera demostración en AR con model-viewer fue de minutos. El riesgo de subestimar la curva de aprendizaje de la AR se confirma, pero se ubica en otro lugar: no en la AR en sí, sino en llevar una experiencia que funciona en escritorio a teléfonos reales con una librería de seguimiento de terceros, donde aparecieron dos defectos independientes sin mensajes de error, que exigieron conocimientos de web móvil y herramientas de diagnóstico que no se tenían preparadas. La estimación de esfuerzo de cualquier trabajo de este tipo debería reservar la mayor parte del tiempo a pruebas en dispositivos físicos y a depuración, no a escribir la escena.
