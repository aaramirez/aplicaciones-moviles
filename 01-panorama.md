---
titulo: "El panorama: nativas, multiplataforma, híbridas y PWA"
curso: "Aplicaciones móviles"
posicion: "Capítulo 01 de 11"
url: https://aaramirez.github.io/aplicaciones-moviles/01-panorama.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El panorama: nativas, multiplataforma, híbridas y PWA

*Tienda Ejemplo vende por su web y quiere una app para sus clientes. Antes de escribir una línea, Esteban Arango tiene que decidir cómo llegar al teléfono: con el lenguaje de cada plataforma, con un solo código para las dos, con la web dentro de una app o con una web que se instala. Este capítulo cuenta qué tiene de distinto un teléfono, cómo se llegó de Symbian y BlackBerry al iPhone, Android y las tiendas, qué gana y qué paga cada uno de los cuatro enfoques, y cómo elegir por los requisitos y no por la moda.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aplicaciones-moviles/01-panorama.html.

## Qué tiene de distinto un teléfono: pantalla, batería, red, sensores y un sistema que manda

Tienda Ejemplo vende hogar, cocina, electrónica y juguetes en diez ciudades de Latinoamérica. Tiene su web, la API de pedidos que construyó Diego Paz en «Backend y APIs» y el panel con que el equipo de atención sigue los pedidos, que hizo Olga Montoya en «Frontend». Ahora quiere una **app** para sus clientes: ver el catálogo, armar el carrito, comprar y seguir los pedidos desde el teléfono. La va a construir **Esteban Arango**, el desarrollador móvil de la tienda. La va a usar, entre muchos otros, **Renata Ortiz**, una clienta de Quito que ya compró por la web: su pedido 59521, con un reloj de pared y dos parlantes, salió el 15 de octubre y le llegó dos días después.

Esteban ya sabe JavaScript y conoce la API. Lo primero que descubre es que un teléfono no es una computadora pequeña.

> **Imagínalo así.** Una computadora es como una oficina propia: abres cuando quieres, la luz no se corta, la puerta queda abierta todo el día y tú decides qué entra. Un teléfono es como un puesto en un mercado con un administrador muy estricto. El administrador te da un espacio pequeño y te lo quita si no lo estás usando. Te corta la luz para ahorrar. Te pide un permiso firmado para cada cosa que quieras sacar del depósito. Y la gente pasa con prisa, con una mano ocupada, a veces bajo la lluvia. Tu puesto puede vender lo mismo que la oficina, pero tiene que estar pensado para ese mercado.

Cinco cosas cambian, y cada una tiene su capítulo en este curso:

- **La pantalla.** Es pequeña, se usa con el dedo y gira. Un dedo es menos preciso que un ratón, así que los botones tienen que ser más grandes, y no existe el «pasar el ratón por encima» (*hover*) para mostrar ayudas. Además, la persona puede tener la letra agrandada en los ajustes del teléfono, y la app tiene que respetarla.
- **La batería.** Cada segundo de procesador, cada consulta de ubicación y cada conexión a la red gasta batería. Por eso el sistema limita lo que una app puede hacer cuando no está en pantalla.
- **La red.** Va y viene: el ascensor, el metro, el paso del Wi-Fi de la casa a los datos móviles. La latencia sube y baja, y una petición puede quedar a medias. Por qué pasa eso en la red celular lo explica [«Cómo funciona un telco», capítulo 24](https://aaramirez.github.io/telco/24-la-red-movil.html); aquí importa que la app tiene que seguir funcionando sin señal (capítulo 7).
- **Los sensores.** Un teléfono trae cámara, micrófono, ubicación por satélite, acelerómetro, lector de huella o de cara y, muchas veces, NFC para pagar. Son la razón de muchas apps, y cada uno se pide con permiso.
- **El sistema manda.** En una computadora un programa abierto sigue abierto. En un teléfono, el sistema operativo pausa la app cuando pasa a segundo plano y la cierra si necesita memoria, sin preguntar (capítulo 6). También decide qué permisos se dan y, en la práctica, por dónde se instalan las apps: las tiendas, con su revisión (capítulo 10).

*Diagrama: **La app de Tienda Ejemplo y lo que construye el curso.** En el centro, el teléfono con la app de la tienda: catálogo, carrito, compra y «Mis pedidos». A la izquierda, quien la usa: Renata Ortiz, con una mano, con señal que va y viene y, a veces, con la letra agrandada. A la derecha, de donde vienen los datos: la API de pedidos que hizo Diego Paz en «Backend y APIs». Arriba, las cuatro formas de construirla, con su capítulo: nativa en iOS (2) y en Android (3), multiplataforma (4), híbrida y PWA (5). Abajo, lo que vale para cualquiera de ellas: ciclo de vida y permisos (6), datos sin conexión (7), patrones (8), seguridad (9), pruebas y tiendas (10) y los prompts para pedírsela a un asistente (11).* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/01-panorama.html#01-diagrama-1))

Una misma app recorre el curso: la de la tienda, con la pantalla «Mis pedidos» de Renata como protagonista. Cada enfoque construye esa misma pantalla, para comparar. El proyecto de código se descarga de [tienda-movil.zip](https://aaramirez.github.io/aplicaciones-moviles/tienda-movil.zip) y solo necesita Node 22.18 o más nuevo y Chrome: no hay que instalar Xcode ni Android Studio para seguir el curso, aunque sirven si los tienes.

### Práctica (en el navegador): Mira la página como la ve un teléfono

Vas a abrir una página del proyecto que muestra lo que la web sabe del aparato (tamaño, puntero, red) y a qué hardware llega, y a convertir tu Chrome en un teléfono simulado. Desde la carpeta `tienda-movil`:

```
npm run servir -- cap01_panorama
```

1. Abre `http://localhost:5173/` y anota tres filas: el ancho de la ventana, «Puntero grueso» y «Con red».
2. Abre las DevTools (F12) y activa la barra de dispositivos (*Device Toolbar*) con Ctrl+Mayús+M (Cmd+Mayús+M en macOS). Elige un teléfono en la lista de dimensiones y recarga.
3. Pulsa el botón de rotación de la barra y mira la orientación.
4. En la pestaña Red (*Network*), cambia «Sin limitación» por «Sin conexión».

**Qué observar:** con la barra de dispositivos cambian el ancho, los píxeles físicos por píxel CSS y el puntero pasa a `sí`: la página cree que la tocan con un dedo. Al girar, la orientación pasa a `horizontal`. Con «Sin conexión», «Con red» pasa a `no` y abajo aparece `Cambió: se cortó la red`, sin recargar: la web se entera de que perdió la señal, y una app bien hecha reacciona a eso. Las filas de hardware dicen qué ofrece tu navegador, no tu equipo: Chrome de escritorio responde `sí` a Bluetooth y `no` a NFC, y Safari en un iPhone responde `no` a las dos. Ese límite reaparece al elegir el enfoque.

## De Symbian y BlackBerry al iPhone (2007), Android (2008) y las tiendas

Antes del iPhone ya había teléfonos inteligentes, y mucha gente los usaba para trabajar. **Symbian** era el sistema de los teléfonos inteligentes de Nokia y de otros fabricantes: en junio de 1998, Psion convirtió su división de software en Symbian Ltd., una empresa conjunta con Ericsson, Motorola y Nokia. **BlackBerry**, de la canadiense Research In Motion (RIM, fundada en 1984), empezó en 1999 con un aparato de bolsillo para leer y responder el correo de la empresa, el BlackBerry 850, y su fuerte fue el correo que llegaba solo, sin que nadie lo pidiera, con un teclado físico completo.

Instalar una app, en esa época, era una pequeña aventura. Se descargaba de la página del fabricante, del portal del operador o de un sitio cualquiera, a veces copiándola desde la computadora con un cable. Cada fabricante tenía sus pantallas y sus reglas, y una app escrita para un modelo no siempre funcionaba en otro.

El 9 de enero de 2007, en la feria Macworld de San Francisco, Apple presentó el **iPhone**: una pantalla táctil grande, sin teclado físico, con un navegador completo. Salió a la venta en Estados Unidos el 29 de junio. Al principio no había forma de instalarle apps de otros: el 11 de junio Apple anunció que los desarrolladores podrían hacer **aplicaciones web** con los estándares de la Web 2.0 que se verían y se comportarían como las del propio teléfono. Es, en germen, la idea de la PWA, ocho años antes de que tuviera nombre.

Del otro lado, el 5 de noviembre de 2007 se presentó **Android** junto con la **Open Handset Alliance**, un grupo de fabricantes, operadores y empresas de software encabezado por Google. El primer teléfono con Android, el HTC Dream, que en Estados Unidos se vendió como T-Mobile G1, se anunció el 23 de septiembre de 2008 y llegó a las tiendas en octubre.

Lo que cambió el negocio fueron **las tiendas de apps** (*app stores*). El 10 de julio de 2008 abrió la **App Store** de Apple, con más de 500 apps; el 22 de octubre del mismo año, la **Android Market** de Google, que el 6 de marzo de 2012 pasó a llamarse **Google Play**. Una tienda junta tres cosas que antes estaban separadas: un lugar único para encontrar apps, el cobro, y una revisión que decide qué entra. Para quien desarrolla, eso significa llegar a todos los teléfonos de una plataforma desde un solo lugar, a cambio de aceptar sus reglas.

Symbian y BlackBerry no sobrevivieron al cambio. El 11 de febrero de 2011 Nokia anunció que adoptaría Windows Phone como su sistema principal y que dejaría Symbian poco a poco; su último teléfono con Symbian fue el 808 PureView, de 2012, y Nokia dejó de mantener Symbian el 1 de enero de 2014. BlackBerry anunció el 28 de septiembre de 2016 que dejaba de diseñar sus propios teléfonos, y el 4 de enero de 2022 apagó los servicios de sus teléfonos sin Android.

*Diagrama: **De Symbian a Kotlin: una línea de tiempo.** De izquierda a derecha, de 1998 a 2022, con tres franjas. Arriba, los sistemas: Symbian (1998, se deja de mantener en 2014), BlackBerry (1999, sus servicios sin Android se apagan en 2022), iPhone (presentado el 9 de enero y a la venta el 29 de junio de 2007) y Android (presentado el 5 de noviembre de 2007; primer teléfono en octubre de 2008). En el medio, las tiendas: App Store (10 de julio de 2008) y Android Market (22 de octubre de 2008), que pasa a llamarse Google Play en 2012. Abajo, las herramientas de este curso: aplicaciones web para el iPhone (junio de 2007), React Native (marzo de 2015), el nombre «Progressive Web Apps» (junio de 2015), Swift (junio de 2014), Kotlin en Android (mayo de 2017) y Flutter 1.0 (diciembre de 2018).* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/01-panorama.html#01-diagrama-2))

Hoy quedan dos plataformas, **iOS** y **Android**, y casi toda app de consumo tiene que estar en las dos. Las herramientas también cambiaron. Apple presentó **Swift** el 2 de junio de 2014 como su nuevo lenguaje para iOS, junto a Objective-C. Google anunció el 17 de mayo de 2017 que Android tendría soporte oficial para **Kotlin**, y desde 2019 Android es *Kotlin-first*: sus bibliotecas, sus ejemplos y su documentación se piensan primero para Kotlin. En paralelo nacieron las herramientas para escribir una sola app para las dos plataformas, que son el tema de buena parte de este curso.

## Nativas: Swift en iOS y Kotlin en Android

Hay cuatro formas de llegar al teléfono, y la diferencia entre ellas está en **qué hay entre tu código y el sistema**.

*Diagrama: **Las cuatro formas de llegar al teléfono.** Cuatro columnas, cada una una pila de capas de arriba abajo. Nativa: tu código en Swift o Kotlin, directamente sobre el SDK del sistema (iOS o Android) y el hardware. Multiplataforma: tu código en Dart, JavaScript, Kotlin o C#, sobre una capa propia del framework (un motor de dibujo, un puente a componentes nativos o la lógica compartida), luego el SDK y el hardware. Híbrida: tu web (HTML, CSS y JavaScript) dentro de un WebView, con plugins que hacen de puente hacia el SDK y el hardware. PWA: tu web, con su manifiesto y su Service Worker, dentro del navegador, que llega al hardware solo hasta donde el navegador lo permite. Debajo de cada columna, cómo llega al teléfono: tienda, tienda, tienda, y un enlace o la tienda.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/01-panorama.html#01-diagrama-3))

Una **app nativa** (*native app*) se escribe con el lenguaje, las bibliotecas y las herramientas que da el dueño de la plataforma: el **SDK** (*Software Development Kit*, kit de desarrollo de software), el conjunto de bibliotecas, compiladores y simuladores con que se programa para un sistema. En iOS es **Swift** con **SwiftUI**, en **Xcode**, que solo corre en una Mac (capítulo 2). En Android es **Kotlin** con **Jetpack Compose**, en **Android Studio**, que corre en Windows, macOS y Linux (capítulo 3). Cada una produce su propio paquete, firmado, que se sube a su tienda.

Lo que se gana es todo lo que la plataforma ofrece, el mismo día en que lo ofrece: cada sensor, cada permiso, cada tipo de notificación, el aspecto y los gestos que la persona ya conoce, y el mejor rendimiento posible. Lo que se paga es que son **dos apps**: dos lenguajes, dos proyectos, dos juegos de pruebas y, casi siempre, dos equipos. Cada cambio se hace dos veces y se publica dos veces.

Las dos interfaces modernas, SwiftUI y Compose, se parecen mucho: describen la pantalla como una función de su estado, la misma idea que React llevó a la web y que se cuenta en [«Aplicaciones web», capítulo 12](https://aaramirez.github.io/aplicaciones-web/12-react.html). Así se ve una fila de «Mis pedidos» en cada una. No hace falta compilarlas: son para comparar la forma.

```
// SwiftUI (iOS): una fila de «Mis pedidos»
struct FilaPedido: View {
    let pedido: Pedido
    var body: some View {
        HStack {
            VStack(alignment: .leading) {
                Text("Pedido \(pedido.pedidoId)").font(.headline)
                Text(pedido.estado)
            }
            Spacer()
            Text(pedido.totalTexto)
        }
    }
}
```

```
// Jetpack Compose (Android): la misma fila
@Composable
fun FilaPedido(pedido: Pedido) {
    Row(Modifier.fillMaxWidth()) {
        Column(Modifier.weight(1f)) {
            Text("Pedido ${pedido.pedidoId}", style = MaterialTheme.typography.titleMedium)
            Text(pedido.estado)
        }
        Text(pedido.totalTexto)
    }
}
```

La estructura es la misma: una fila con una columna de dos textos a la izquierda y el total a la derecha. Cambian el lenguaje, los nombres (`HStack` y `Row`, `VStack` y `Column`) y la forma de empujar el total al borde (`Spacer()` en SwiftUI, `weight(1f)` en Compose). Para una sola fila da igual; para una app entera son dos códigos que mantener al día.

## Multiplataforma: un código y dos apps compiladas

Un framework **multiplataforma** (*cross-platform*) permite escribir la app una vez y producir las dos, la de iOS y la de Android. El resultado sigue siendo una app de verdad, instalada desde la tienda y compilada para el teléfono; lo que cambia es que entre tu código y el sistema hay una capa del framework. Hay tres formas de hacer esa capa, y el capítulo 4 las recorre con su código:

- **Dibujar con su propio motor.** **Flutter**, de Google, con el lenguaje **Dart**, no usa los botones ni las listas del sistema: dibuja cada píxel de la pantalla con su propio motor de dibujo, igual en los dos teléfonos. Su versión 1.0, la primera estable, salió el 4 de diciembre de 2018.
- **Usar los componentes nativos.** **React Native**, presentado por Facebook en marzo de 2015, se escribe en JavaScript con la forma de React, pero cada `<View>` o `<Text>` termina siendo un componente nativo de iOS o de Android. Para Esteban, que ya sabe JavaScript, es el camino más corto.
- **Compartir solo la lógica.** **Kotlin Multiplatform**, de JetBrains, comparte en Kotlin lo que no se ve (el modelo, el repositorio, las reglas del negocio, la conexión con la API) y deja que cada plataforma tenga su interfaz nativa, o compartida con Compose Multiplatform.

**.NET MAUI** (*Multi-platform App UI*), de Microsoft, es la opción para los equipos que ya escriben C#: un solo proyecto que produce las apps de iOS y de Android con controles nativos.

Lo que se gana es un solo código, un solo equipo y una sola forma de probar, con un resultado que en la mayoría de las apps no se distingue de una nativa. Lo que se paga es esa capa intermedia. Cuando Apple o Google sacan algo nuevo, llega primero a las apps nativas y después al framework. Cuando la app necesita un sensor que el framework no cubre, hay que escribir un **módulo nativo** (*native module*) en Swift y en Kotlin de todos modos. Y el equipo depende de las decisiones y de la salud de un proyecto que no controla.

## Híbridas: la web dentro de una app

Una **app híbrida** (*hybrid app*) es una app nativa casi vacía que dentro tiene un **WebView**: un componente que muestra páginas web, como un navegador sin barra de direcciones. La interfaz es HTML, CSS y JavaScript, la misma tecnología de la web de la tienda, y cuando la página necesita algo del teléfono (la cámara, las notificaciones, el almacenamiento seguro) lo pide a través de un **puente** (*bridge*) de **complementos** (*plugins*) escritos en el lenguaje de cada plataforma.

Las herramientas de este enfoque son **Apache Cordova**, heredero de PhoneGap y el primero en popularizar ese puente, y **Capacitor**, su sucesor moderno, del equipo de **Ionic**, que además ofrece componentes con el aspecto de iOS y de Android. El capítulo 5 arma la app de la tienda con ellas.

Lo que se gana es reutilizar casi todo lo que el equipo ya tiene: la web, sus componentes, sus pruebas y su gente. Es el camino más barato si la tienda ya tiene una web móvil buena. Lo que se paga es que, en el fondo, es una página web: el desplazamiento, las animaciones y los gestos se notan distintos de los del sistema, y el rendimiento depende del WebView. Además, las tiendas no quieren webs disfrazadas. Las reglas de revisión de App Store lo dicen en su punto 4.2: la app debe incluir funciones, contenido e interfaz que la eleven por encima de un sitio web empaquetado (*repackaged website*). Una híbrida que solo envuelve la web de la tienda corre ese riesgo.

## PWA: la web que se instala

Una **PWA** (*Progressive Web App*, aplicación web progresiva) es una web que el navegador permite **instalar**: tiene su ícono en la pantalla de inicio, se abre en su propia ventana sin la barra del navegador y funciona sin conexión. No pasa por ninguna tienda (aunque puede publicarse en algunas) y se actualiza como cualquier web: al publicar, todos tienen la versión nueva.

El nombre lo propusieron Alex Russell y Frances Berriman en un artículo de junio de 2015, para un tipo de web que el navegador podía tratar como app. Tres piezas la hacen posible, y el capítulo 5 las arma paso a paso:

- un **manifiesto** (*web app manifest*), un archivo JSON con el nombre, el ícono y los colores de la app;
- un **Service Worker**, un programa en JavaScript que el navegador pone entre la página y la red, y que puede responder desde una copia guardada cuando no hay señal;
- **HTTPS**, porque un intermediario con tanto poder solo se permite en un origen seguro (o en `localhost`, mientras se desarrolla).

Lo que se gana es una sola base de código para iOS, Android y la computadora, sin revisión ni comisiones de tienda, con un enlace como forma de llegar. Lo que se paga es que la PWA solo llega al hardware hasta donde la deja el navegador. Llega a la cámara y a la ubicación, con permiso. Al Bluetooth y al NFC llega en Chrome para Android, pero no en el iPhone, como mostró la práctica anterior. Y en iOS tiene más límites que en Android, que el capítulo 5 detalla. Para una app de consulta y compra como la de la tienda, eso puede bastar; para una que lee una pulsera por Bluetooth, no.

*Diagrama: **Lo que gana y lo que paga cada enfoque.** Una tabla de cuatro columnas (nativa, multiplataforma, híbrida y PWA) y seis filas. Lenguaje: Swift y Kotlin; Dart, JavaScript, Kotlin o C#; HTML, CSS y JavaScript; HTML, CSS y JavaScript. Códigos que mantener: dos; uno (más módulos nativos si hace falta); uno; uno. Interfaz: la del sistema; la del framework o la del sistema; web; web. Hardware: todo; casi todo, con módulos nativos; lo que den los plugins; lo que dé el navegador. Cómo llega: tienda; tienda; tienda; enlace o tienda. Actualizar: revisión de la tienda; revisión de la tienda; revisión de la tienda (y la web dentro); al publicar. Las celdas fuertes van en verde y las débiles en naranja.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/01-panorama.html#01-diagrama-4))

## Cómo elegir: equipo, presupuesto, rendimiento y acceso al hardware

Ningún enfoque gana siempre. La pregunta útil no es «¿cuál es el mejor?», sino «¿cuál conviene para esta app, con este equipo y este presupuesto?». Esteban la ordena en preguntas, de la que más descarta a la que menos:

1. **¿Cuántas plataformas, y quién la hace?** Si la app es solo para Android y el equipo ya sabe Kotlin, no hay nada que compartir: nativa.
2. **¿Necesita hardware avanzado o un rendimiento exigente?** Bluetooth, NFC, sensores en segundo plano, gráficos pesados: la web y el WebView quedan cortos. Queda nativa, si hay equipo o presupuesto para dos, o una multiplataforma compilada, si no.
3. **¿Tiene que estar en las tiendas?** Si basta con un enlace y el hardware está al alcance del navegador, una PWA es lo más simple.
4. **¿Qué sabe el equipo y cuánto hay para gastar?** Un equipo web con poco presupuesto: híbrida. Con más presupuesto: React Native. Un equipo de C#: .NET MAUI. Uno de Kotlin: Kotlin Multiplatform.

*Diagrama: **El árbol de decisión del capítulo.** De arriba abajo, cuatro rombos de pregunta. ① ¿Una sola plataforma y un equipo que ya la domina? Sí: nativa. No: sigue. ② ¿Hardware avanzado o rendimiento exigente? Sí: nativa (si hay equipo nativo o presupuesto alto), Kotlin Multiplatform (equipo de Kotlin), .NET MAUI (equipo de C#) o Flutter (los demás). No: sigue. ③ ¿Tiene que estar en las tiendas? No: PWA. Sí: sigue. ④ ¿Qué equipo y qué presupuesto? Web con poco presupuesto: híbrida; web con más: React Native; C#: .NET MAUI; Kotlin: Kotlin Multiplatform; nativo con presupuesto alto: nativa, y si no, Kotlin Multiplatform; sin equipo móvil: híbrida o Flutter. Abajo, una nota: «sin conexión no cambia la rama: todos los enfoques pueden funcionar sin red».* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/01-panorama.html#01-diagrama-5))

Fíjate en lo que **no** está en el árbol: funcionar sin conexión. Es un requisito importante, y para la app de la tienda es obligatorio, pero no decide el enfoque, porque los cuatro pueden cumplirlo: la nativa y la multiplataforma con una base de datos en el teléfono, la híbrida y la PWA con el Service Worker y el almacenamiento del navegador. Lo que cambia es cómo se resuelve, no si se puede. Lo mismo pasa con la cámara para una foto: hasta la web llega a ella.

El caso de Tienda Ejemplo pasa así por el árbol. La app es para iOS y Android. No necesita más hardware que las notificaciones. Tiene que estar en las tiendas, porque ahí la buscan los clientes. El equipo escribe JavaScript (la web y el panel de Olga) y el presupuesto es medio. Resultado: **React Native**. Con poco presupuesto, el mismo árbol diría híbrida; si la tienda se conformara con un enlace, PWA. Este curso igual construye la pantalla «Mis pedidos» en los cuatro enfoques: para elegir bien hay que haberlos visto.

> **Laboratorio interactivo: Elegir el enfoque según el caso: mueve los requisitos y mira la recomendación**
>
> Empieza con el caso de la tienda y cambia un requisito a la vez: las plataformas, el hardware (cámara o Bluetooth y NFC), el rendimiento, si tiene que estar en las tiendas, si funciona sin conexión, qué sabe el equipo y el presupuesto. El árbol se ilumina por donde pasa la decisión, el teléfono muestra cómo llegaría la app y la lectura explica cada paso. Es el mismo árbol de `cap01_panorama/elegir.mjs`: con los mismos requisitos, la misma respuesta.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-moviles/01-panorama.html#01-lab-1

### Práctica (en la terminal): El mismo árbol en la terminal

Vas a correr el árbol de decisión del laboratorio como un script de Node y sus pruebas. Desde la carpeta `tienda-movil`:

```
node cap01_panorama/elegir.mjs
node cap01_panorama/elegir.mjs --presupuesto bajo
node cap01_panorama/elegir.mjs --tienda no --hardware camara
node --test cap01_panorama/elegir.test.mjs
```

1. Compara la respuesta del primer comando con la del laboratorio en su estado inicial.
2. Prueba una combinación propia, por ejemplo `--hardware avanzado --equipo kotlin`, y búscala en el diagrama del árbol.
3. Abre `cap01_panorama/elegir.test.mjs` y lee la prueba «sin conexión no cambia la elección».

**Qué observar:** el primer comando imprime los siete requisitos del caso de la tienda y `Enfoque: Multiplataforma con componentes nativos. Por ejemplo: React Native (JavaScript).`, con un camino de dos pasos y la nota sobre la base local. Con `--presupuesto bajo` cambia a `Híbrida` y aparece el aviso de la regla 4.2 de App Store; con `--tienda no --hardware camara`, a `PWA`, con la nota de que la web llega a la cámara con permiso. Las pruebas terminan en `ℹ pass 8`; una de ellas recorre las 1.080 combinaciones posibles de requisitos y comprueba que ninguna queda sin respuesta.

Una decisión así merece quedar por escrito, con las opciones que se descartaron y por qué: es un **registro de decisión de arquitectura** (*Architecture Decision Record*, ADR), como explica [«Ingeniería de software», capítulo 9](https://aaramirez.github.io/desarrollo-de-aplicaciones/09-arquitectura-como-decision.html). Dentro de dos años, cuando alguien pregunte por qué la app de la tienda está en React Native, la respuesta no dependerá de la memoria de Esteban.

> **En la práctica.** En las empresas, la elección casi nunca es pura. Es común encontrar apps nativas con algunas pantallas web dentro (los términos y condiciones, una sección de ayuda, una promoción que cambia cada semana), porque esas pantallas se actualizan sin pasar por la revisión de la tienda. También es común lo contrario: una app multiplataforma con unos pocos módulos nativos para lo que el framework no cubre, como un lector de códigos o un pago con NFC. Y muchos equipos empiezan por la web móvil y la PWA para validar la idea, y solo después invierten en una app de tienda. Las herramientas que nombra este capítulo son ejemplos públicos; la decisión sale de las mismas preguntas del árbol: plataformas, hardware, rendimiento, tiendas, equipo y presupuesto.

## Lo que te llevas

**Elegir el enfoque por los requisitos y no por la moda.** Un teléfono no es una computadora pequeña: la pantalla se toca, la batería se acaba, la red va y viene, los sensores se piden con permiso y el sistema cierra la app cuando quiere. Desde 2007 y 2008 hay dos plataformas, iOS y Android, y dos tiendas que deciden qué entra. Para llegar a ellas hay cuatro caminos. La nativa da todo, pero son dos apps. La multiplataforma da un código para las dos, con una capa del framework en medio. La híbrida reutiliza la web dentro de un WebView, a riesgo de sentirse web y de que la tienda la rechace. Y la PWA es la web instalable, sin tienda, hasta donde el navegador la deja llegar. El árbol del capítulo ordena la decisión: plataformas y equipo, hardware y rendimiento, tiendas, y equipo y presupuesto. Funcionar sin conexión no decide: los cuatro pueden.

## Pruébate

### Pruébate

- **¿Qué cinco cosas hacen distinto a un teléfono de una computadora?**
  Respuesta: La pantalla pequeña y táctil, la batería, la red que va y viene, los sensores que se piden con permiso y un sistema que pausa y cierra la app cuando quiere.
- **¿Qué juntaron las tiendas de apps de 2008 que antes estaba separado?**
  Respuesta: Un lugar único para encontrar apps, el cobro y una revisión que decide qué entra.
- **¿En qué se diferencian Flutter y React Native, si los dos son multiplataforma?**
  Respuesta: Flutter dibuja cada píxel con su propio motor; React Native traduce sus componentes a los componentes nativos de cada sistema.
- **¿Por qué una app híbrida puede ser rechazada en App Store?**
  Respuesta: Porque la regla 4.2 pide que la app vaya más allá de un sitio web empaquetado; una híbrida que solo envuelve la web corre ese riesgo.
- **¿Qué tres piezas hacen que una web sea una PWA?**
  Respuesta: El manifiesto, el Service Worker y servirla por HTTPS (o desde localhost mientras se desarrolla).
- **¿Por qué funcionar sin conexión no aparece en el árbol de decisión?**
  Respuesta: Porque los cuatro enfoques pueden cumplirlo: cambia cómo se resuelve (base local o Service Worker), no qué enfoque conviene.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué fue Java ME y cómo se instalaban las apps en los teléfonos antes de las tiendas?
   Pista: busca «Java ME MIDlet» y «J2ME».
2. ¿Qué es un APK y qué es un Android App Bundle (AAB), y por qué Google Play pide el segundo?
   Pista: busca «Android App Bundle» en developer.android.com.
3. ¿Qué comisión cobran App Store y Google Play por las ventas dentro de una app, y qué cambió con las leyes de mercados digitales de los últimos años?
   Pista: busca «App Store small business program» y «Digital Markets Act app stores».
4. ¿Qué es una Trusted Web Activity y cómo permite publicar una PWA en Google Play?
5. ¿Por qué Xcode solo corre en una Mac, y qué alternativas usan los equipos que compilan apps de iOS en la nube?
   Pista: busca «macOS build runners iOS CI».

## Para saber más

### Para saber más

- [Apple Reinvents the Phone with iPhone](https://www.apple.com/newsroom/2007/01/09Apple-Reinvents-the-Phone-with-iPhone/) · el comunicado de Apple del 9 de enero de 2007, en inglés
- [iPhone 3G on Sale Tomorrow](https://www.apple.com/newsroom/2008/07/10iPhone-3G-on-Sale-Tomorrow/) · el comunicado del 10 de julio de 2008 con la apertura de la App Store, en inglés
- [Android Announces Support for Kotlin](https://android-developers.googleblog.com/2017/05/android-announces-support-for-kotlin.html) · el anuncio de Google del 17 de mayo de 2017, en inglés
- [Progressive Web Apps: Escaping Tabs Without Losing Our Soul](https://infrequently.org/2015/06/progressive-apps-escaping-tabs-without-losing-our-soul/) · el artículo de Alex Russell de 2015 que bautizó a las PWA, en inglés
- [Aplicaciones web progresivas, en MDN](https://developer.mozilla.org/es/docs/Web/Progressive_web_apps) · qué es una PWA y cómo se arma, en español
- [App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/) · las reglas de revisión de Apple, incluida la 4.2, en inglés
