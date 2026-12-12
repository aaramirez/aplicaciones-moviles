---
titulo: "Híbridas y PWA"
curso: "Aplicaciones móviles"
posicion: "Capítulo 05 de 11"
url: https://aaramirez.github.io/aplicaciones-moviles/05-hibridas-y-pwa.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Híbridas y PWA

*Esteban Arango ya sabe que la app de Tienda Ejemplo puede escribirse dos veces, en Swift y en Kotlin, o una vez con Flutter o React Native. Queda el camino que empieza en lo que él ya sabe hacer: la web. Este capítulo mete la tienda en un WebView y le da acceso a la cámara con Cordova y Capacitor, y después la convierte en una PWA que Renata Ortiz instala en la pantalla de inicio y que abre su catálogo, su carrito y sus pedidos sin señal. El protagonista es el Service Worker: un intermediario entre la app y la red que decide, recurso por recurso, si responde la copia guardada o va a buscar la nueva. Al final, lo que una PWA todavía no puede hacer en iOS y en Android.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aplicaciones-moviles/05-hibridas-y-pwa.html.

## La web dentro de una app: el *WebView*

Esteban Arango, el desarrollador móvil de Tienda Ejemplo, escribe JavaScript todos los días. En el [capítulo 4](https://aaramirez.github.io/aplicaciones-moviles/04-multiplataforma.html) vio cómo Flutter dibuja la pantalla con su propio motor y cómo React Native usa componentes nativos. Hay una opción más directa: no traducir nada. La app es una página web, con su HTML, su CSS y su JavaScript, que corre dentro de una ventana de navegador incrustada en una app nativa.

> **Imagínalo así.** Piensa en una vitrina dentro de una tienda de un centro comercial. El local (la app nativa) tiene su letrero, su puerta y su lugar en el directorio del centro. Pero lo que el cliente mira está detrás del vidrio, y se puede cambiar sin tocar el local. Si la vitrina necesita algo del edificio, como luz, alarma o una llave del depósito, se la pide al encargado del local, que sí tiene acceso.

Esa vitrina es el **WebView** (*vista web*), un componente del sistema operativo que dibuja contenido web dentro de una app, sin la barra de direcciones ni los botones del navegador. En iOS es **WKWebView**, con el motor WebKit de Safari. En Android es **Android System WebView**, con el motor Chromium de Chrome. Lo usan muchas apps que no se dicen híbridas: la pantalla de términos y condiciones, la página de pago de una pasarela o el navegador que se abre dentro de una red social cuando tocas un enlace.

Una **app híbrida** (*hybrid app*) lleva la idea al extremo: casi toda la interfaz vive en el WebView, y la parte nativa es un contenedor delgado. El problema aparece en cuanto la app necesita el teléfono. Una página web no puede abrir la cámara con todas sus opciones, leer los contactos ni recibir una notificación con la app cerrada. Para eso hace falta el encargado del local: un **puente** (*bridge*) que lleva mensajes del JavaScript al código nativo y trae la respuesta.

*Diagrama: **El puente entre el WebView y el hardware.** A la izquierda, la app nativa con el WebView adentro: el catálogo, el carrito y mis pedidos son HTML, CSS y JavaScript, y el botón «Fotografiar el recibo» llama a `Camera.getPhoto()`. ① La llamada cruza el puente como un mensaje con el nombre del plugin, el método y los datos. ② Del otro lado, el código nativo del plugin (en Swift o en Kotlin) abre la cámara del sistema. ③ El resultado vuelve al puente. ④ En el JavaScript, la promesa se cumple con la foto. Abajo, el motor de cada plataforma: WKWebView con WebKit en iOS, y Android System WebView con Chromium en Android. Cada capacidad del teléfono necesita su plugin.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/05-hibridas-y-pwa.html#05-diagrama-1))

El precio del puente es doble. Cada cruce cuesta tiempo, así que una animación que pide datos nativos sesenta veces por segundo se nota. Y la interfaz es web dentro de un teléfono, así que el desplazamiento, los gestos y los controles tienen que imitar los de cada plataforma, o la app se siente «como una página». La ganancia es grande para un equipo web: un solo código, las mismas herramientas de siempre y la posibilidad de reusar lo que ya existe.

## Cordova y PhoneGap: el puente hacia el hardware

El primer puente popular nació en 2008: **PhoneGap**, un proyecto de código abierto de la empresa Nitobi. En 2011 Adobe compró Nitobi y donó el código a la Apache Software Foundation, donde entró como «Callback» y pasó a llamarse **Apache Cordova**. En octubre de 2012 Cordova ya era un proyecto de primer nivel de Apache. Desde entonces, PhoneGap fue la distribución de Adobe sobre Cordova, con un servicio en la nube, PhoneGap Build, que compilaba las apps sin tener Xcode ni Android Studio.

Una app de Cordova tiene tres piezas: la carpeta `www/` con la web, un `config.xml` con el nombre, el identificador (para la tienda, `com.ejemplo.tienda`) y los permisos, y los **plugins** (*complementos*), cada uno con su parte en JavaScript y su parte nativa. El JavaScript espera el evento `deviceready`, que avisa que el puente está listo, y desde ahí llama a los plugins:

```
document.addEventListener("deviceready", () => {
  // cordova-plugin-camera: el plugin pone navigator.camera
  navigator.camera.getPicture(
    (datos) => mostrarRecibo(datos),          // éxito
    (error) => avisar("No se pudo usar la cámara"),
    { quality: 80, destinationType: Camera.DestinationType.FILE_URI },
  );
});
```

Fíjate en el estilo: dos funciones de respuesta, una para el éxito y otra para el error. Es el JavaScript de 2012, antes de que las promesas fueran comunes. Cordova compila con los comandos `cordova platform add android` y `cordova build`, que a su vez llaman a las herramientas de cada plataforma: para iOS sigue haciendo falta una Mac con Xcode.

**El fin de PhoneGap.** En agosto de 2020 Adobe anunció que dejaba de desarrollar PhoneGap y PhoneGap Build, y que el servicio cerraba el 1 de octubre de 2020. El proyecto Cordova respondió el 14 de agosto de 2020 con «Goodbye PhoneGap»: Cordova seguía activo, mantenido por su comunidad. Y sigue. Al momento de escribir, su herramienta de línea de comandos va en la versión 13.0.0 (25-11-2025), `cordova-android` en la 15.1.0 (22-07-2026) y `cordova-ios` en la 8.2.0 (09-11-2026), según el blog del proyecto y el registro de npm. Lo vas a encontrar en apps que llevan años en las tiendas; para empezar una nueva, casi todos miran a Capacitor.

*Diagrama: **De PhoneGap a Capacitor, de 2008 a 2026.** Dos carriles sobre la misma línea de tiempo. Arriba, PhoneGap y Cordova: Nitobi crea PhoneGap en 2008; Adobe compra Nitobi en 2011 y el código pasa a Apache como Callback y luego Cordova; en octubre de 2012 es proyecto de primer nivel; en 2020 Adobe termina PhoneGap y PhoneGap Build cierra el 1 de octubre; en noviembre de 2025 sale Cordova CLI 13 y en 2026 `cordova-android` 15.1 y `cordova-ios` 8.2. Abajo, Ionic y Capacitor: Ionic Framework en 2013, sobre Cordova; Ionic 4 con *web components* en enero de 2019; Capacitor 1.0 en mayo de 2019; Ionic 8 y Capacitor 6 en abril de 2024; Ionic 9 en agosto de 2026 y Capacitor 9 el 30 de noviembre de 2026. Las fechas son las de los anuncios oficiales y las del registro de npm.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/05-hibridas-y-pwa.html#05-diagrama-2))

## Ionic y Capacitor

Cordova resolvía el acceso al hardware, pero no la interfaz: cada equipo dibujaba sus botones y sus listas. En 2013 apareció **Ionic Framework**, una biblioteca de componentes de interfaz para apps híbridas, con el aspecto de iOS en un iPhone y el de Material Design en Android. Al principio funcionaba solo con Angular. Desde Ionic 4 (enero de 2019) sus componentes son **web components** (*componentes web*), elementos HTML propios como `<ion-list>` o `<ion-button>`, y se usan con Angular, React, Vue o sin marco. La versión 9 salió en agosto de 2026.

El mismo equipo publicó en mayo de 2019 **Capacitor 1.0**, el reemplazo de Cordova en su pila. Capacitor cambia tres cosas:

1. **Los proyectos nativos son tuyos.** Cordova regenera las carpetas de iOS y Android en cada compilación, y lo que cambies a mano se pierde. Capacitor crea una carpeta `ios/` y una `android/` que se guardan en el repositorio y se abren en Xcode y Android Studio como cualquier proyecto nativo. Si mañana una pantalla necesita ser nativa, se escribe ahí.
2. **Plugins con promesas y paquetes de npm.** La cámara es `@capacitor/camera`, y su API es la de JavaScript moderno.
3. **La misma web sirve como PWA.** Muchos plugins de Capacitor tienen una versión web: el mismo código corre en la app instalada desde la tienda y en el navegador.

```
import { Camera, CameraResultType } from "@capacitor/camera";

const foto = await Camera.getPhoto({ quality: 80, resultType: CameraResultType.Uri });
mostrarRecibo(foto.webPath);
```

Llevar la web de la tienda a Capacitor son cuatro comandos (necesitan `npm install` y, para correr la app, Android Studio o Xcode, así que aquí quedan para leer): `npm install @capacitor/core @capacitor/cli`, `npx cap init`, `npx cap add android` y `npx cap sync`, que copia la web a los proyectos nativos e instala los plugins. Capacitor también acepta muchos plugins de Cordova, lo que facilita migrar. La versión actual, Capacitor 9, salió el 30 de noviembre de 2026.

Con un puente moderno, la pregunta deja de ser «¿se puede?» y pasa a ser «¿hace falta la tienda?». Si la tienda de Esteban no necesita nada que la web no tenga, puede saltarse el contenedor.

## PWA: el manifiesto y la instalación

Una **PWA** (*Progressive Web App*, aplicación web progresiva) es un sitio web que el teléfono trata como una app: se instala con un ícono en la pantalla de inicio, se abre en su propia ventana sin la barra del navegador y funciona sin conexión. No pasa por una tienda ni por un WebView de otra app: corre en el navegador del sistema. «Progresiva» quiere decir que mejora con lo que el navegador ofrece: en uno viejo es una página normal; en uno moderno, una app.

Dos piezas la hacen posible. La primera es el **manifiesto** (*web app manifest*), un archivo JSON que se enlaza desde el HTML con `<link rel="manifest" href="/manifest.webmanifest">` y le dice al sistema cómo se llama la app, qué ícono usar y cómo abrirla. El de la tienda, en la carpeta `cap05_hibridas_y_pwa/` del proyecto:

```
{
  "id": "/",
  "name": "Tienda Ejemplo",
  "short_name": "Tienda",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#f6f7fb",
  "theme_color": "#2457c5",
  "icons": [
    { "src": "/iconos/icono-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "/iconos/icono-512.png", "sizes": "512x512", "type": "image/png" },
    { "src": "/iconos/icono-maskable-512.png", "sizes": "512x512",
      "type": "image/png", "purpose": "maskable" }
  ]
}
```

`short_name` es el texto bajo el ícono, donde no cabe uno largo. `start_url` es la página que abre el ícono. `display: "standalone"` pide una ventana propia, sin barra de direcciones. `theme_color` tiñe la barra de estado. Y el ícono **maskable** (*recortable*) deja aire alrededor del dibujo para que Android lo recorte en círculo, en gota o en cuadrado sin cortar la bolsa de la tienda.

**Cuándo Chrome ofrece instalarla.** Según la guía de criterios de web.dev, Chrome dispara el evento `beforeinstallprompt` cuando la app no está instalada, se sirve por HTTPS (`localhost` cuenta como seguro), el manifiesto trae `name` o `short_name`, íconos de 192 y de 512 px, `start_url`, un `display` de `fullscreen`, `standalone`, `minimal-ui` o `window-controls-overlay`, y no pide `prefer_related_applications`, y además la persona tocó la página al menos una vez y la miró 30 segundos. Antes también exigía un Service Worker con un manejador de `fetch`. Ya no para instalar desde el menú: Chrome quitó ese requisito en la versión 108 en Android y en la 112 en el escritorio. `app.js` guarda el evento y muestra su propio botón:

```
let pedidoDeInstalacion = null;
addEventListener("beforeinstallprompt", (e) => {
  e.preventDefault();                  // no mostrar la barra de Chrome todavía
  pedidoDeInstalacion = e;
  botonInstalar.hidden = false;        // escondido por omisión: no todos lo disparan
});
botonInstalar.addEventListener("click", () => pedidoDeInstalacion.prompt());
```

**En iPhone y iPad no hay evento.** Safari no dispara `beforeinstallprompt`: Renata instala la tienda desde Compartir, con «Agregar a la pantalla de inicio». Desde iOS 26 cambió algo de fondo: según el blog de WebKit (15-09-2025), todo sitio que se agrega a la pantalla de inicio se abre como app web por omisión, con o sin manifiesto, y Safari ya no exige nada para la «instalabilidad». El manifiesto sigue sirviendo: de ahí salen el nombre y los íconos.

Una PWA también puede llegar a Google Play: una **Trusted Web Activity** (*actividad web de confianza*) es una app de Android mínima que abre la PWA en Chrome a pantalla completa, y la herramienta Bubblewrap la genera a partir del manifiesto. La App Store es más estricta: su regla 4.2 pide que una app vaya «más allá de un sitio web reempaquetado».

*Diagrama: **Del manifiesto a la pantalla de inicio.** A la izquierda, el `manifest.webmanifest` de la tienda. En el centro, lo que revisa Chrome en Android y en el escritorio: HTTPS o `localhost`, nombre, íconos de 192 y 512 px, `start_url`, un `display` de app, que `prefer_related_applications` no sea `true`, que no esté instalada y que la persona haya tocado la página y la haya mirado 30 segundos. Si cumple, `beforeinstallprompt` y el botón «Instalar la app»; también queda «Instalar app» en el menú. Abajo, iPhone y iPad: sin evento ni botón propio, Compartir y «Agregar a la pantalla de inicio»; desde iOS 26, todo sitio agregado así abre como app web. A la derecha, el resultado: ícono propio y ventana sin barra.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/05-hibridas-y-pwa.html#05-diagrama-3))

### Práctica (en el navegador): El manifiesto y la instalación en el panel Aplicación

Con la PWA levantada como en la práctica de la sección siguiente («Levanta la PWA y corre sus pruebas»), vas a ver lo que Chrome lee del manifiesto y a instalar la tienda en tu computadora. No hace falta un teléfono.

1. Abre `http://localhost:5173/` en Chrome y las DevTools (F12). Ve al panel **Aplicación** (*Application*) y elige **Manifiesto** (*Manifest*) en la columna de la izquierda.
2. Lee la sección de identidad (nombre, nombre corto), la de presentación (`start_url`, `display`, colores) y los íconos. Marca la casilla que muestra la zona segura de los íconos recortables.
3. Busca la sección de instalabilidad (*Installability*), si tu versión la muestra.
4. En la barra de direcciones, toca el ícono de instalar (o el botón «Instalar la app» de la tienda). Abre la app instalada y luego desinstálala desde su menú.

**Qué observar:** Chrome muestra «Tienda Ejemplo», «Tienda», `start_url` `/` y `display` `standalone`, y cuatro íconos: 192, 512, el recortable de 512 y el SVG. Con la zona segura activa, el círculo cae dentro del fondo azul del ícono recortable sin cortar la bolsa. No aparece ningún error de instalabilidad: la misma revisión, hecha por el protocolo de las DevTools en Chrome 158, devolvió una lista vacía. El botón «Instalar la app» puede tardar unos segundos en aparecer: Chrome espera a que hayas tocado la página. La app instalada abre en su ventana propia, sin barra de direcciones.

## Service Workers: interceptar peticiones y guardar en caché

La segunda pieza es la que hace que la tienda abra sin señal. Un **Service Worker** (*trabajador de servicio*) es un archivo JavaScript que el navegador instala aparte de la página y que se pone **entre la app y la red**: cada petición de la página, sea un HTML, una imagen o una llamada a la API, pasa primero por él, y él decide qué responder.

> **Imagínalo así.** Piensa en la recepcionista de una oficina. Cuando alguien pide un documento, ella decide: si es el formulario de siempre, lo saca del cajón sin llamar a nadie; si es el estado de un trámite, llama a la oficina central y, si no contestan, entrega la última copia que archivó con la fecha bien visible. Quien pidió el documento no sabe si hubo llamada o cajón. El Service Worker es esa recepcionista, y la caché es su cajón.

Tres reglas lo definen. Solo funciona en un **contexto seguro** (*secure context*): HTTPS, o `localhost` para desarrollar. Tiene un **alcance** (*scope*): controla las páginas de la carpeta donde vive y de las de abajo, por eso `sw.js` está en la raíz de la app. Y no toca la página: no ve el DOM ni las variables de `app.js`, y habla con ella solo por mensajes y por las respuestas que entrega.

Su ciclo de vida tiene cinco pasos. La página lo **registra**; el navegador lo descarga y lo **instala**, y ahí la tienda guarda en la caché su **cascarón** (*app shell*), lo mínimo para dibujar la app sin red: el HTML, el JavaScript, el CSS y los íconos, doce archivos. Si ya hay una versión anterior controlando pestañas abiertas, la nueva **espera**. Cuando le toca, se **activa** y borra las cachés de versiones viejas. Desde ahí **controla**: cada petición dispara su evento `fetch`.

```
// app.js: registrarlo (como módulo, para que pueda importar estrategias.mjs)
navigator.serviceWorker.register("/sw.js", { type: "module" });

// sw.js: al instalarse, guardar el cascarón
self.addEventListener("install", (evento) => {
  evento.waitUntil(caches.open("cascaron-v1").then((c) => c.addAll(CASCARON)));
});

// sw.js: cada petición de la app pasa por aquí
self.addEventListener("fetch", (evento) => {
  const { estrategia, cache } = elegir(evento.request.url, evento.request.method, evento.request.mode);
  if (estrategia === "primero-red") evento.respondWith(primeroRed(evento.request, cache, dep));
  // … y las demás
});
```

Las copias van en la **Cache API** (*API de caché*), un almacén de pares petición y respuesta que el Service Worker abre con `caches.open(nombre)`. No es la caché HTTP del navegador, que decide sola con las cabeceras `Cache-Control`: esta la maneja tu código, y nada sale de ahí si tu código no lo saca. El Service Worker de la tienda es de tipo módulo; según los datos de compatibilidad de MDN, Chrome los acepta desde la versión 91, Safari desde la 15 y Firefox desde la 147. `waitUntil` le dice al navegador que no dé por terminado el paso hasta que la promesa se cumpla; si un archivo del cascarón falla, la instalación entera falla y queda la versión anterior.

*Diagrama: **El Service Worker entre la app y la red.** Arriba, el ciclo de vida: 1 registrar desde `app.js`; 2 instalar, que guarda los 12 archivos del cascarón en `cascaron-v1`; 3 esperar, si la versión anterior controla pestañas; 4 activar, que borra las cachés viejas; 5 controlar. Abajo, una petición sin señal con cuatro participantes: la pantalla Mis pedidos, el Service Worker, la caché `pedidos-v1` y la red. ① La pantalla pide `GET /api/v1/pedidos?clienteId=1042`. ② `elegir()` dice «primero la red» y el Service Worker la intenta. ③ Sin señal, `fetch` falla. ④ Busca la petición en la caché. ⑤ Responde la copia de la última vez con la cabecera `X-Origen: cache`, y la pantalla avisa «Copia guardada en el teléfono». La pantalla nunca supo que no había red.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/05-hibridas-y-pwa.html#05-diagrama-4))

La pantalla no sabe nada de cachés. `app.js` llama a la API con el cliente de `comun/api.js`, el mismo sobre `data` y el mismo `ErrorDeApi` del [panel de Frontend](https://aaramirez.github.io/frontend/05-consumir-apis.html). Lo único que agrega es leer la cabecera `X-Origen` que pone el Service Worker, para decirle la verdad a Renata: «recién traído» o «copia guardada».

> **Laboratorio interactivo: Una PWA que funciona sin conexión: activa el modo avión y mira qué responde el Service Worker**
>
> El teléfono simulado tiene la PWA de la tienda. Ábrela una primera vez con red, visita el catálogo y «Mis pedidos», y activa el modo avión. Recarga la app, recorre las cuatro pestañas, agrega algo al carrito e intenta comprar. Luego apaga el Service Worker y repite. Mira qué cachés se llenan, qué responde cada petición y cuántas se resolvieron sin red. Simulado, con las mismas reglas de `estrategias.mjs`.
>
> Lo que pasó por el Service Worker (lo último arriba):
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-moviles/05-hibridas-y-pwa.html#05-lab-1

### Práctica (en la terminal): Levanta la PWA y corre sus pruebas

Vas a descargar el proyecto, levantar la API de pedidos y servir la carpeta del capítulo, y a correr las pruebas de las estrategias. Necesitas Node 22.18 o más nuevo y Chrome; no hay `npm install`.

```
# Windows (PowerShell)
curl.exe -L -o tienda-movil.zip https://aaramirez.github.io/aplicaciones-moviles/tienda-movil.zip
tar -xf tienda-movil.zip
cd tienda-movil
node --test "cap05_hibridas_y_pwa/*.test.mjs"
npm run api

# macOS y Linux
curl -L -o tienda-movil.zip https://aaramirez.github.io/aplicaciones-moviles/tienda-movil.zip
unzip tienda-movil.zip
cd tienda-movil
node --test "cap05_hibridas_y_pwa/*.test.mjs"
npm run api
```

Deja esa terminal abierta. En otra, desde `tienda-movil`, escribe `npm run servir -- cap05_hibridas_y_pwa` y abre `http://localhost:5173/` en Chrome.

1. Lee el final de la salida de las pruebas.
2. En Chrome, abre las DevTools (F12), el panel **Aplicación** y, a la izquierda, **Service Workers**. Lee el estado.
3. Recarga la página y mira la terminal de `servir`: anota qué archivos se piden ahora.
4. Agrega una «Cafetera modelo A» y una «Olla modelo E», ve al carrito y toca «Comprar». Después abre «Mis pedidos».

**Qué observar:** las pruebas terminan con `ℹ tests 12`, `ℹ pass 12` y `ℹ fail 0`. El panel muestra `sw.js` con el estado *activated and is running* (activado y corriendo). En la primera carga, la terminal anota las peticiones de la página y, después de `/sw.js` y `/estrategias.mjs`, las de los doce archivos del cascarón: es la instalación. Al recargar, el cascarón ya no se pide (sale de la caché); sí se piden `/api/v1/productos`, que se revalida por detrás, y las imágenes, que se guardan esa vez y no se vuelven a pedir. El carrito dice «Total: 90,80 USD» y la compra, «Pedido 60234 creado: 90,80 USD.». En «Mis pedidos» aparece el 60234 `creado` arriba del 59521 `entregado`, con la línea «Recién traído de la API.».

## Estrategias de caché: primero la caché, primero la red y obsoleto mientras revalida

Cada recurso de la tienda tiene una pregunta distinta. El HTML del cascarón casi nunca cambia y tiene que estar ya. El catálogo cambia poco, y un precio de ayer por unos segundos no le hace daño a nadie. El estado de un pedido es justo lo que Renata abrió la app para ver. Por eso no hay una sola estrategia: hay una por tipo de recurso.

**Primero la caché** (*cache first*): si está guardado, se responde sin tocar la red; si no, se va a la red y se guarda. Es instantáneo y funciona sin señal, pero el dato solo cambia cuando cambia el nombre de la caché, con una versión nueva del Service Worker. La tienda la usa para el cascarón y para las imágenes del catálogo, que se guardan la primera vez que se ven.

**Primero la red** (*network first*): se pide a la red y, si responde, se guarda la respuesta; si falla, o tarda más de un plazo, se responde la copia. Con red, el dato está al día; sin red, queda la última versión. El costo es la espera: con una red lenta, la pantalla tarda lo que tarde la red, hasta el plazo. La tienda la usa para «Mis pedidos», con un plazo de 3 segundos, y trata un `502` o un `503` como si no hubiera red.

**Obsoleto mientras revalida** (*stale-while-revalidate*): se responde la copia al instante y, al mismo tiempo, se pide a la red la versión nueva y se guarda para la próxima vez. La pantalla aparece sin esperar y se pone al día sola, con una visita de atraso. La tienda la usa para el catálogo. El nombre viene de la directiva de HTTP del mismo nombre.

```
export async function obsoletoMientrasRevalida(peticion, nombre, dep, alActualizar = () => {}) {
  const cache = await dep.caches.open(nombre);
  const guardada = await cache.match(peticion);
  const actualizacion = dep.fetch(peticion)            // la red, en paralelo
    .then(async (nueva) => { if (nueva.ok) await cache.put(peticion, nueva.clone()); return nueva; })
    .catch(() => null);
  alActualizar(actualizacion);                          // en sw.js: evento.waitUntil(...)
  if (guardada) return marcar(guardada, "cache");       // lo viejo, ya
  const nueva = await actualizacion;                    // la primera vez no hay copia: espera
  if (nueva) return marcar(nueva, "red");
  throw new Error("sin copia guardada y sin red");
}
```

Las tres reciben la caché y `fetch` como parámetros (`dep`). En el Service Worker son los del navegador; en `estrategias.test.mjs`, una caché y una red falsas, y por eso las pruebas corren en Node sin abrir Chrome. Una cuarta estrategia completa la tabla: **solo la red** (*network only*). Comprar es un `POST`, y la Cache API ni siquiera acepta guardar uno (`cache.put` lanza un error). Sin red, la compra falla y la app lo dice. Guardar el pedido para mandarlo después, sin duplicarlo, es la cola de cambios del [capítulo 7](https://aaramirez.github.io/aplicaciones-moviles/07-datos-sin-conexion.html), con la clave de idempotencia de [Backend y APIs](https://aaramirez.github.io/backend/16-idempotencia.html).

| Recurso | Estrategia | Por qué |
|---|---|---|
| El cascarón | primero la caché, guardado al instalar | sin él no hay app; cambia solo con una versión nueva |
| Las imágenes | primero la caché, al verlas | pesan y casi nunca cambian |
| El catálogo | obsoleto mientras revalida | aparece ya; un precio con una visita de atraso se tolera |
| Mis pedidos | primero la red, 3 s como máximo | el estado tiene que estar al día; sin red, la última copia |
| Comprar | solo la red | una compra no se inventa |

*Diagrama: **Las tres estrategias de caché, lado a lado.** Primero la caché: ① ¿está guardado?; si sí, responde ya; si no, ② red, guarda y responde. Sirve para el cascarón y las imágenes; sin red funciona si ya se guardó; el dato nuevo solo llega con una versión nueva. Primero la red: ① red con un plazo de 3 s; si responde, guarda y responde; si falla o tarda, ② la copia guardada. Sirve para mis pedidos; sin red, la copia; con red, siempre lo nuevo, pero espera a la red. Obsoleto mientras revalida: ① responde ya la copia y, a la vez, ② pide a la red y guarda para la próxima. Sirve para el catálogo; el dato nuevo, en la visita siguiente. Abajo, solo la red, para comprar.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/05-hibridas-y-pwa.html#05-diagrama-5))

Nada de esto hay que escribirlo a mano en un proyecto real. **Workbox**, la biblioteca de Google para Service Workers, trae las mismas estrategias con los nombres `CacheFirst`, `NetworkFirst`, `StaleWhileRevalidate`, `NetworkOnly` y `CacheOnly`, y genera la lista del cascarón al compilar. Los marcos web con soporte de PWA suelen usarla por debajo. El proyecto las escribe en menos de cien líneas para que se vea cada decisión.

> **Laboratorio interactivo: Elige la estrategia de caché para cada recurso y mira el resultado con red lenta**
>
> Para cada recurso de la tienda (el cascarón, el catálogo, las imágenes, mis pedidos y comprar), elige una estrategia. Cambia la red entre Wi-Fi, lenta, colgada y sin conexión, decide si es la primera visita o la segunda, y si el servidor cambió el precio de la cafetera y el estado del pedido 60234. Mira cuánto tarda en aparecer el catálogo, qué recursos funcionan y cuántos datos viejos ve Renata. Tiempos simulados: la caché tarda 0,05 s y «primero la red» espera 3 s como máximo, como el proyecto.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-moviles/05-hibridas-y-pwa.html#05-lab-2

### Práctica (en el navegador): Sin conexión y con red lenta

Con la PWA abierta en `http://localhost:5173/` y el Service Worker activo, como en la práctica anterior, vas a cortar la red desde las DevTools, a frenarla y a mirar qué guardó cada caché.

1. En el panel **Aplicación**, abre **Almacenamiento en caché** (*Cache storage*) y toca cada caché: `cascaron-v1`, `catalogo-v1`, `imagenes-v1` y `pedidos-v1`. Anota cuántas entradas tiene cada una.
2. Ve al panel **Red** (*Network*) y cambia «Sin limitación» (*No throttling*) por **Sin conexión** (*Offline*). Recarga la página y recorre «Catálogo», «Mis pedidos» y «Ayuda». Intenta comprar algo.
3. Vuelve a poner la red y elige en la misma lista el perfil más lento que traiga tu Chrome (en las versiones recientes, «3G»). Con la caché del navegador desactivada (casilla *Disable cache*), recarga y abre «Mis pedidos». Mira la columna «Tamaño» (*Size*) de cada petición.
4. Al terminar, vuelve a «Sin limitación».

**Qué observar:** las cachés tienen 12, 1, 6 y 1 entradas. Sin conexión, la barra dice «sin conexión», el catálogo y «Mis pedidos» aparecen con la línea «Copia guardada en el teléfono. Se actualiza cuando haya red.», y «Ayuda» muestra «Esta página no está guardada en el teléfono» en lugar del error del navegador. Comprar responde «Sin conexión: el pedido no se envió. Tu carrito sigue aquí…». Con la red lenta, los archivos del cascarón dicen *(ServiceWorker)* en «Tamaño» y llegan al instante, mientras que la petición de pedidos sí va a la red y tarda: es «primero la red». La casilla *Disable cache* apaga la caché HTTP, no la del Service Worker.

## Lo que una PWA todavía no puede hacer en iOS y en Android

Una PWA corre en el navegador, y el navegador decide qué le presta. En Android, Chrome presta casi todo. En iPhone y iPad todos los navegadores usan WebKit (fuera de la Unión Europea, donde Apple permite otros motores desde iOS 17.4), así que lo que Safari no tiene, no lo tiene ninguna PWA en iOS.

**Lo que ya se puede en iOS.** Las notificaciones *push* llegaron con iOS y iPadOS 16.4, en marzo de 2023: según el anuncio de WebKit (16-02-2023), solo para apps web agregadas a la pantalla de inicio y con un permiso que se pide después de un toque de la persona. La misma versión trajo la **Badging API**, el número sobre el ícono. El recorrido completo de un *push* por APNs y FCM es del [capítulo 6](https://aaramirez.github.io/aplicaciones-moviles/06-ciclo-de-vida.html). Y una app web en la pantalla de inicio guarda sus datos aparte: WebKit explicó en 2020 que Safari borra el almacenamiento de un sitio tras siete días de uso sin visitarlo, pero que una app de la pantalla de inicio lleva su propia cuenta de días.

**Lo que no.** La tabla de abajo resume los datos de compatibilidad de MDN, consultados el 4-12-2026. Lo que falta en iOS es, sobre todo, trabajo en segundo plano y hardware: no hay sincronización en segundo plano (Background Sync, ni Background Fetch), ni Bluetooth, USB o NFC desde la web, ni evento de instalación. Del lado de Android, Chrome no tiene Badging API, y Web NFC existe solo en Chrome para Android, desde la versión 89.

*Diagrama: **Lo que una PWA puede hacer en Android con Chrome y en iPhone con Safari.** Una tabla de ocho filas. Botón de instalación propio: Android sí, iPhone no (Compartir y «Agregar»). Notificaciones *push*: Android sí; iPhone sí desde iOS 16.4, solo instalada. Número en el ícono: Android no en Chrome; iPhone sí desde 16.4, instalada. Sincronizar en segundo plano: Android sí, iPhone no. Bluetooth y USB: Android sí, iPhone no. NFC: Android sí desde Chrome 89, iPhone no. Elegir contactos: Android sí, iPhone solo con una opción experimental. Publicar en la tienda: Google Play con una Trusted Web Activity; la App Store pide más que un sitio empaquetado. Abajo, la nota de la Unión Europea en 2024.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/05-hibridas-y-pwa.html#05-diagrama-6))

**Lo que pasó en la Unión Europea en 2024.** En febrero de 2024, con las versiones de prueba de iOS 17.4, Apple anunció que quitaría las apps web de la pantalla de inicio en la Unión Europea: decía que no era práctico mantenerlas con las obligaciones de la Ley de Mercados Digitales (*Digital Markets Act*), que permite otros motores de navegador. Tras las quejas de desarrolladores, el 1 de marzo de 2024 dio marcha atrás: las apps web siguieron funcionando, construidas sobre WebKit (lo cuenta, entre otros, 9to5Mac en su nota de ese día). La lección para Esteban no es europea: lo que una PWA puede hacer en iOS depende de una decisión de Apple, y conviene revisar el estado actual antes de prometer una función.

¿Qué hace entonces la tienda? Lo de siempre: decidir por los requisitos, como en el [capítulo 1](https://aaramirez.github.io/aplicaciones-moviles/01-panorama.html). Si Renata necesita catálogo, carrito, pedidos y un aviso cuando su pedido sale, una PWA alcanza en los dos sistemas, con la condición de que en iPhone la instale. Si necesita leer una etiqueta NFC en la tienda física o sincronizar en segundo plano en iOS, hace falta un contenedor nativo, y Capacitor deja empezar por la misma web.

> **En la práctica.** Los dos caminos de este capítulo se combinan más de lo que parece. Muchos equipos publican la misma base web como PWA y, envuelta con Capacitor, en las tiendas: la PWA sirve para quien llega por un enlace, y la app de la tienda para quien quiere las funciones que la web no tiene. Lo que más se rompe en producción no es el código de las estrategias, que bibliotecas como Workbox resuelven bien, sino el cambio de versión. Un Service Worker viejo que sigue sirviendo un cascarón viejo deja a los usuarios en una versión que el equipo ya olvidó, a veces contra una API que cambió. Por eso la tienda versiona sus cachés (`cascaron-v1`), borra las viejas al activarse y le muestra a Renata «Hay una versión nueva» en lugar de cambiarle la app a mitad de una compra. Y como Lighthouse quitó su categoría PWA en la versión 12 (abril de 2024), la revisión de instalabilidad se hace en el panel Aplicación de Chrome o, en una prueba automática, con el protocolo de las DevTools, como la que verificó la carpeta de este capítulo.

## Lo que te llevas

**El Service Worker como intermediario entre la app y la red.** Una app híbrida mete la web en un WebView y le presta el hardware por un puente: Cordova, heredero de PhoneGap, lo inventó, y Capacitor lo moderniza con proyectos nativos propios, plugins con promesas y la misma web como PWA. Una PWA se salta el contenedor: el manifiesto le da nombre, ícono y ventana propia, y el Service Worker se pone entre la pantalla y la red para responder cada petición con la estrategia que le toca. Primero la caché para el cascarón y las imágenes, que tienen que estar ya. Primero la red, con un plazo, para lo que tiene que estar al día, como el estado de un pedido. Obsoleto mientras revalida para lo que puede llegar con una visita de atraso, como el catálogo. Y solo la red para una compra, que no se inventa. La pantalla no sabe de cachés: pide como siempre y dice de dónde vinieron los datos. Lo que la PWA no puede hacer depende del navegador de cada sistema, y en iOS de Apple: se revisa con fecha antes de elegir. El [capítulo 6](https://aaramirez.github.io/aplicaciones-moviles/06-ciclo-de-vida.html) sigue con lo que pasa cuando el sistema manda la app al fondo, y con el *push* de «Tu pedido 59521 salió».

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre una app híbrida y una PWA?**
  Respuesta: La híbrida es una app nativa que muestra la web en un WebView y accede al hardware por un puente con plugins; se publica en las tiendas. La PWA corre en el navegador del sistema, se instala desde él y no necesita contenedor.
- **¿Qué cambió Capacitor respecto de Cordova en los proyectos nativos?**
  Respuesta: Cordova los regenera en cada compilación; Capacitor los crea una vez, se guardan en el repositorio y se abren en Xcode y Android Studio como proyectos normales.
- **¿Por qué la página de compra usa «solo la red»?**
  Respuesta: Porque una compra no puede responderse desde una copia: sería mentir. Además, la Cache API no guarda peticiones `POST`.
- **Con red lenta, ¿qué estrategia hace esperar más a «Mis pedidos» y cuánto como máximo en la tienda?**
  Respuesta: Primero la red: espera a la red hasta el plazo de 3 s y, si no responde, entrega la copia.
- **Renata abre el catálogo y ve un precio viejo, pero la vez siguiente ve el nuevo. ¿Qué estrategia es?**
  Respuesta: Obsoleto mientras revalida: respondió la copia y, en paralelo, guardó la respuesta nueva para la próxima visita.
- **¿Por qué Lighthouse ya no sirve para revisar si la tienda es instalable?**
  Respuesta: Porque la versión 12 quitó la categoría PWA; la revisión de instalabilidad quedó en el panel Aplicación de las DevTools.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **Content Security Policy** y por qué Cordova y Capacitor recomiendan declararla en el HTML de la app?
   Pista: busca «Cordova Content-Security-Policy whitelist».
2. ¿Qué cuota de espacio le da cada navegador a la Cache API y qué pasa cuando se llena?
   Pista: busca «storage quotas and eviction criteria» en MDN y `navigator.storage.estimate()`.
3. ¿Cómo valida Android que una Trusted Web Activity y el sitio son del mismo dueño?
   Pista: busca «Digital Asset Links assetlinks.json».
4. ¿Qué es la *navigation preload* de un Service Worker y qué problema de la estrategia «primero la red» ataca?
   Pista: busca «NavigationPreloadManager».
5. ¿Qué son las *Isolated Web Apps* que propone Chrome y en qué se diferencian de una PWA?
   Pista: busca «Isolated Web Apps explainer».

## Para saber más

### Para saber más

- [Learn PWA](https://web.dev/learn/pwa/) · el curso de web.dev sobre manifiesto, Service Workers, caché e instalación, en inglés
- [Using Service Workers](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API/Using_Service_Workers) · la guía de MDN, con el ciclo de vida y la Cache API, en inglés
- [workbox-strategies](https://developer.chrome.com/docs/workbox/modules/workbox-strategies) · las estrategias de caché de Workbox, con un diagrama de cada una, en inglés
- [Capacitor](https://capacitorjs.com/docs) · la documentación oficial, con la guía de migración desde Cordova, en inglés
- [Goodbye PhoneGap](https://cordova.apache.org/announcements/2020/08/14/goodbye-phonegap.html) · el anuncio del proyecto Cordova del 14 de agosto de 2020, en inglés
- [WebKit Features in Safari 26.0](https://webkit.org/blog/17333/webkit-features-in-safari-26-0/) · las apps web en la pantalla de inicio de iOS 26, en inglés
