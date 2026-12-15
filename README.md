<p align="center"><img src="imagenes/logo.png" width="150" alt="Logo de HE Character"></p>

<h1 align="center">HE Character — Manual de uso</h1>

<p align="center">Captura de movimiento con una sola cámara para personajes por piezas · Windows · versión 0.1</p>

---

<p align="center"><a href="https://github.com/hectorescamillamath/hecharacter/raw/main/descargas/HE-Character-0.1.zip"><b>⬇ Descargar HE Character 0.1 para Windows (.zip)</b></a></p>

<p align="center">Gratis · Windows 10 u 11 · requiere Python 3.10 o superior y una cámara web · ver <a href="#1-instalación">instalación</a></p>

---

HE Character convierte tus movimientos frente a la cámara en los movimientos de un **personaje 2D por piezas**. Funciona como un presentador de noticias: de la cintura hacia arriba, con movimientos contenidos, mientras hablas a la cámara.

- Tu **tronco**, tu **cabeza**, tus **brazos** y tus **manos** mueven las piezas del personaje.
- Los **gestos de tu cara** (sonreír, sorprenderte, fruncir el ceño…) cambian la **expresión** del personaje. En un personaje sin cara, como el Profe Ranger con su casco, la expresión es una variante del símbolo π.
- Funciona **en vivo** (con cámara virtual para OBS, Meet, Zoom o Teams) y **desde un video grabado**, que se exporta a MP4, a video con fondo verde o con transparencia, o a un proyecto de **HE Animate**.
- Los niños pueden crear **su propio personaje** dibujándolo en una plantilla de papel.

Todo se procesa **en tu computador**: las imágenes de la cámara, los videos y los dibujos no se envían a ninguna parte.

![HE Character](imagenes/personaje.png)

## Contenido

1. [Instalación](#1-instalación)
2. [Ideas clave](#2-ideas-clave)
3. [Pestaña 1 · Personaje](#3-pestaña-1--personaje)
4. [Pestaña 2 · En vivo con la cámara](#4-pestaña-2--en-vivo-con-la-cámara)
5. [Cámara virtual para OBS, Meet, Zoom o Teams](#5-cámara-virtual-para-obs-meet-zoom-o-teams)
6. [Pestaña 3 · Desde un video](#6-pestaña-3--desde-un-video)
7. [Exportar](#7-exportar)
8. [Crear personajes](#8-crear-personajes)
9. [Privacidad](#9-privacidad)
10. [Atajos de teclado](#10-atajos-de-teclado)
11. [Solución de problemas](#11-solución-de-problemas)
12. [Historial de versiones](#12-historial-de-versiones)

---

## 1. Instalación

**Requisitos**
- Windows 10 u 11 y una **cámara web** (la del portátil sirve).
- **Python 3.10 o superior**: descárgalo de <https://www.python.org/downloads/> y, en el instalador, marca **«Add python.exe to PATH»**.
- **FFmpeg**, para exportar video (lo instala `instalar.bat` si falta; también sirve si ya existe en `C:\ffmpeg`).
- Opcional: **OBS Studio** (gratuito), solo para la [cámara virtual](#5-cámara-virtual-para-obs-meet-zoom-o-teams).
- Conexión a internet durante la instalación y la primera vez que enciendes la cámara.

**Pasos**
1. **Descarga** [HE-Character-0.1.zip](https://github.com/hectorescamillamath/hecharacter/raw/main/descargas/HE-Character-0.1.zip).
2. **Desbloquéalo**: clic derecho sobre el archivo → *Propiedades* → marca **«Desbloquear»** → *Aceptar*.
3. **Descomprímelo** en la misma carpeta donde está HE Animate, si lo tienes, para que las dos carpetas queden una junto a la otra. Por ejemplo:
   ```
   C:\APPS CLAUDE\EditorAnimacion   ← HE Animate
   C:\APPS CLAUDE\HECharacter       ← HE Character
   ```
   Así HE Character usa los personajes de la biblioteca de HE Animate.
4. Entra en `HECharacter` y haz doble clic en **`instalar.bat`**. Instala las librerías (PySide6, NumPy, Pillow, MediaPipe, pyvirtualcam y sounddevice), revisa FFmpeg y crea el acceso directo **HE Character** en el escritorio y en el menú Inicio. Si Windows muestra «Windows protegió su PC», pulsa *Más información* → *Ejecutar de todas formas*.
5. Abre el programa desde el ícono del escritorio.

**Modelos de reconocimiento.** La primera vez que enciendes la cámara o analizas un video, el programa pide permiso para descargar los modelos de MediaPipe (de Google, gratuitos; unos 27 MB en total). Quedan en la carpeta `modelos` y no se vuelven a descargar.

**Actualizar a una versión nueva:** descomprime el .zip nuevo **encima** de la carpeta anterior y vuelve a ejecutar `instalar.bat`. Tus personajes y sus ajustes se conservan.

> Si el programa no abre, ejecuta `iniciar.bat` para ver el mensaje de error.

## 2. Ideas clave

| Concepto | Qué es |
|---|---|
| **Personaje** | Un personaje por piezas de HE Animate (`.hepersonaje`), uno creado con la plantilla, o uno de los dos de prueba incluidos. |
| **Partes** | Qué pieza del personaje hace de tronco, de cabeza, de expresión y de cada tramo de los brazos. El programa lo adivina; tú lo corriges si hace falta. |
| **Expresión** | La pieza que cambia de imagen: el símbolo π del casco, una cara dibujada, un visor. Cada imagen de esa pieza es una *variante*. |
| **Pose neutra** | Tu postura natural, mirando a la cámara. Todo movimiento se mide desde ella. |
| **Ficha** | Los ajustes de cada personaje (partes, expresiones, manos, movimiento, encuadre). Se guardan solos. |
| **Proyecto `.hechar`** | Un video analizado con sus marcas de expresión, para seguir trabajando otro día. |

## 3. Pestaña 1 · Personaje

![Pestaña Personaje](imagenes/personaje.png)

**A la izquierda**, la lista de personajes:
- **Incluido:** *Casco π (prueba)*, un presentador con casco y símbolo π, y el *Robot de HE Animate*.
- **Biblioteca de HE Animate:** los personajes que guardaste en HE Animate.
- **HE Character:** los que creaste con la plantilla, si HE Animate no está instalado al lado.

Debajo están **Abrir un personaje (.hepersonaje)…**, **Crear desde una plantilla dibujada…**, **Descargar la plantilla para dibujar…** y **Actualizar la lista**.

**En el centro**, la vista previa. Con *Probar* lo ves en pose neutra o saludando, con *Expresión* pruebas cada variante y *Hablando* simula la reacción a la voz.

**A la derecha**, la ficha del personaje:

- **Partes del personaje:** tronco, cabeza o casco, expresión y los tres tramos de cada brazo (brazo, antebrazo y mano). *Izquierda* y *derecha* son los lados de la pantalla.
- **Expresiones: gesto de tu cara → variante del símbolo.** Cada fila une un gesto con una variante. Puedes agregar filas, quitarlas y cambiar la **Sensibilidad**: más baja pide un gesto más exagerado. Gestos disponibles: sonreír, subir las cejas, fruncir el ceño, abrir mucho la boca, sorpresa, boca en «o», bajar las comisuras, guiñar cada ojo, cerrar los ojos, girar o inclinar la cabeza, mirar arriba o abajo y hablar.
- **Manos: gesto de tu mano → variante de la mano.** Mano abierta, puño cerrado, señalando y pulgar arriba. Sirve si las manos del personaje tienen varias imágenes.
- **Movimiento:** cuánto siguen al cuerpo el giro del tronco, la cabeza, los brazos y las manos; cuánto se desplaza el personaje; cuánto sigue el símbolo a tu mirada (efecto de profundidad dentro del casco) y el **suavizado**.
- **Cuando hablas:** el símbolo brilla, crece un poco, la cabeza asiente, o nada.
- **Modo espejo** (viene activado): como frente a un espejo, al levantar tu mano derecha se mueve el brazo de la derecha de la pantalla. Desactívalo si prefieres que el personaje te mire como otra persona.
- **Encuadre:** tamaño del video (horizontal Full HD o HD, vertical para reels, cuadrado), escala y posición del personaje, y fondo: color sólido, imagen, verde para croma o transparente al exportar.

## 4. Pestaña 2 · En vivo con la cámara

![Pestaña En vivo](imagenes/envivo.png)

1. Elige la cámara y pulsa **Encender la cámara**.
2. Ponte de frente, de la cintura hacia arriba y con buena luz. Durante el primer segundo quédate quieto: el programa toma esa postura como **pose neutra**. Si cambias de silla o de lugar, pulsa **Calibrar: tomar mi pose neutra** (cuenta tres segundos).
3. Muévete con calma: el personaje te sigue. Arriba de los controles se ve qué está reconociendo (cuerpo, cara, cada mano), los cuadros por segundo y el tiempo de análisis.
4. **Seguir los gestos de las manos** activa el reconocimiento de puño, señalar y pulgar. Apágalo si el computador va lento.
5. **Voz:** marca *Usar el micrófono* para que el personaje reaccione cuando hablas, según la opción *Cuando hablas* de la ficha.
6. **Expresión a mano:** haz clic sobre la imagen del personaje y pulsa **1 a 9** para poner una expresión; **0** vuelve a la automática. La misma tecla otra vez también vuelve a la automática.
7. **Grabar una toma:** graba tu imagen de la cámara y tu voz en `Videos\HE Character`. Al terminar, el programa ofrece abrirla en *Desde un video* para analizarla con calma, marcar expresiones y exportarla con la mejor calidad.

## 5. Cámara virtual para OBS, Meet, Zoom o Teams

1. Instala **OBS Studio** (gratuito) desde <https://obsproject.com>. Con instalarlo suele bastar y no hace falta tenerlo abierto. Si la cámara virtual no aparece, abre OBS una vez, pulsa *Iniciar cámara virtual*, detenla y cierra OBS.
2. En HE Character, con la cámara encendida, marca **Cámara virtual**.
3. En Meet, Zoom, Teams u OBS, elige como cámara **OBS Virtual Camera**. Lo que ves en HE Character es lo que verán los demás.

Si el programa dice que no encuentra la cámara virtual, cierra OBS (si estaba usando su propia cámara virtual) y vuelve a marcar la casilla.

## 6. Pestaña 3 · Desde un video

![Pestaña Desde un video](imagenes/desdevideo.png)

1. **Abrir un video…** (MP4, MOV, AVI, MKV o WEBM) y espera el análisis. *Análisis rápido* usa la mitad de los cuadros: sirve para pruebas.
2. A la izquierda ves tu video original y en el centro el personaje. Reproduce, pausa o arrastra la barra. La franja de abajo muestra en color las expresiones automáticas y tus marcas.
3. **Marcar una expresión a mano:** elige la variante, el tramo (*Desde* y *Hasta*, con los botones *Aquí*) y pulsa **Agregar la marca**, o usa **2 s desde aquí**. Tus marcas mandan sobre la expresión automática; una marca *base* deja el símbolo normal aunque hagas un gesto.
4. **Pose neutra:** el programa la calcula con todo el video. Si al principio estabas acomodándote, ubica un momento en que estés en tu postura natural y pulsa **Usar este momento como pose neutra**.
5. **Guardar el proyecto** crea un archivo `.hechar` con el análisis y las marcas, para seguir otro día con **Abrir un proyecto…**.

## 7. Exportar

**Exportar el video…** abre una ventana con:

| Formato | Para qué |
|---|---|
| Video MP4 con el fondo elegido | Publicar directamente. |
| Video MP4 con fondo verde | Montarlo con croma en HE Video u otro editor. |
| Video con transparencia MOV (ProRes 4444) | Editores profesionales. |
| Video con transparencia WEBM (VP9) | Navegadores y editores que aceptan WEBM. |
| Secuencia de imágenes PNG | Cualquier editor; también sin FFmpeg. |

Puedes exportar solo un **tramo**, e **incluir el audio** del video original (tu voz).

**Llevar a HE Animate…** crea un proyecto `.heanim` con el movimiento convertido en claves (unas 15 por segundo) y tu voz como audio. Ábrelo en HE Animate para retocar poses, agregar objetos, textos o cámara.

## 8. Crear personajes

El **[tutorial para crear personajes](https://github.com/hectorescamillamath/heanimate/blob/main/TUTORIAL-PERSONAJES.md)** explica, con imágenes, los dos caminos:

- **Por piezas en HE Animate**, como el Profe Ranger: torso, casco, símbolo π, brazos, antebrazos y manos, con las expresiones como variantes del símbolo (`feliz.png`, `sorpresa.png`, `pensando.png`, `enojado.png`, `triste.png`).
- **Con la plantilla para niños:** se imprime, se dibuja cada parte en su recuadro, se toma una foto y **Crear desde una plantilla dibujada…** arma el personaje solo, con sus caras asociadas a los gestos.

![Expresiones del símbolo π](imagenes/expresiones.png)

## 9. Privacidad

- La imagen de la cámara, los videos y las fotos de la plantilla **se procesan en tu computador** y no se envían a ninguna parte.
- Lo único que el programa descarga son los modelos de MediaPipe, una sola vez y después de pedirte permiso.
- Las tomas se guardan en `Videos\HE Character`; los personajes y sus fichas, en las carpetas del programa o en la biblioteca de HE Animate.

## 10. Atajos de teclado

| Tecla | Acción (en vivo, con clic previo sobre la imagen del personaje) |
|---|---|
| **1 – 9** | Poner la expresión con ese número (la lista está en *Expresión a mano*). |
| **0** | Volver a la expresión automática. |
| La misma tecla otra vez | Volver a la expresión automática. |

## 11. Solución de problemas

| Problema | Qué hacer |
|---|---|
| La cámara no enciende | Cierra los programas que la estén usando (Meet, Zoom, la app Cámara) y prueba con otro número en la lista de cámaras. |
| El personaje tiembla | Sube el **Suavizado** en *Movimiento*, mejora la luz y aléjate un poco de la cámara. |
| El personaje queda torcido en reposo | Pulsa **Calibrar: tomar mi pose neutra** mirando de frente. |
| Los brazos se mueven al revés | Activa o desactiva **Modo espejo**, o revisa las *Partes del personaje*. |
| Una expresión salta sola | Baja su **Sensibilidad**. Si no se activa nunca, súbela. |
| No se reconocen las manos | Deja las manos a la vista, sin salir del cuadro, y con *Seguir los gestos de las manos* marcado. |
| No aparece la cámara virtual | Instala OBS Studio y vuelve a marcar *Cámara virtual*. |
| El análisis o el modo en vivo van lentos | Desmarca *Seguir los gestos de las manos* o usa *Análisis rápido*. |
| No aparecen los formatos de video al exportar | Falta FFmpeg: ejecuta otra vez `instalar.bat`; mientras tanto, usa la secuencia PNG. |
| Un personaje de HE Animate no aparece | Guárdalo en la biblioteca de HE Animate, revisa que las dos carpetas estén una junto a la otra y pulsa *Actualizar la lista*. |

## 12. Historial de versiones

### 0.1 — 15 de diciembre de 2026
- Primera versión.
- Captura de cuerpo, cabeza, gestos de la cara y de las manos con una sola cámara (MediaPipe), con calibración de la pose neutra y suavizado.
- Expresiones por gestos de la cara, con sensibilidad ajustable, y expresiones a mano con el teclado o con marcas en el video.
- Modo en vivo con micrófono, cámara virtual y grabación de tomas.
- Modo desde un video con proyectos `.hechar`, exportación a MP4, fondo verde, MOV, WEBM y PNG, y paso a HE Animate (`.heanim`).
- Plantilla para que los niños dibujen su propio personaje y lo armen desde una foto.
- Personajes de prueba: *Casco π* y el robot de HE Animate.
