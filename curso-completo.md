# Aplicaciones móviles

> Cómo se construye una app para el teléfono: nativa, multiplataforma, híbrida o PWA, con su ciclo de vida, sus datos sin conexión, sus patrones de arquitectura, su seguridad y el camino hasta la tienda.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/aplicaciones-moviles/

---

# Tabla de contenido

*Los 11 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aplicaciones-moviles/temario.html.

## Parte 1 · El panorama

Las formas de construir una app y cómo elegir entre ellas.

### 01. El panorama: nativas, multiplataforma, híbridas y PWA

Cuatro formas de llegar al teléfono, lo que gana y lo que paga cada una.

- Qué tiene de distinto un teléfono: pantalla, batería, red, sensores y un sistema que manda
- De Symbian y BlackBerry al iPhone (2007), Android (2008) y las tiendas
- Nativas: Swift en iOS y Kotlin en Android
- Multiplataforma: un código y dos apps compiladas
- Híbridas: la web dentro de una app
- PWA: la web que se instala
- Cómo elegir: equipo, presupuesto, rendimiento y acceso al hardware

**Laboratorios**

- Elegir el enfoque según el caso: mueve los requisitos (cámara, sin conexión, presupuesto, equipo) y mira la recomendación

**Lo que te llevas:** Elegir el enfoque por los requisitos y no por la moda.

## Parte 2 · Nativas

Lo justo de Swift y de Kotlin para leer y escribir la pantalla principal de la app en cada plataforma.

### 02. iOS nativo: Swift y SwiftUI

Lo justo de Swift, la interfaz declarativa de SwiftUI y las herramientas de Apple.

- Xcode, el simulador y la cuenta de desarrollador
- Swift en lo justo: `let` y `var`, opcionales, structs, clases y protocolos
- `async`/`await` en Swift
- SwiftUI: la interfaz como función del estado (la idea viene de React; su historia está en Aplicaciones web)
- Estado y flujo de datos: `@State`, `@Binding` y objetos observables
- Navegación y listas
- UIKit: lo que todavía vas a encontrar en proyectos existentes

**Laboratorios**

- Un editor de SwiftUI simulado: cambia el estado y mira la vista recalcularse
- Opcionales en Swift: desenvuelve un valor de cada forma y mira cuándo falla

**Lo que te llevas:** Interfaz declarativa con estado observable.

### 03. Android nativo: Kotlin y Jetpack Compose

Lo justo de Kotlin (nulabilidad y corrutinas) y la interfaz declarativa de Compose.

- Android Studio, el emulador y la fragmentación de versiones y dispositivos
- Kotlin en lo justo: `val` y `var`, nulabilidad, clases de datos y funciones de extensión
- Corrutinas y `Flow`
- Jetpack Compose: funciones composables y recomposición
- Estado en Compose y `ViewModel`
- Navegación y listas perezosas
- Las vistas XML: lo que todavía vas a encontrar en proyectos existentes

**Laboratorios**

- La nulabilidad de Kotlin: escribe una línea que pueda fallar con `null` y mira al compilador detenerla
- Recomposición: cambia un estado y mira qué composables se vuelven a dibujar

**Lo que te llevas:** Seguridad frente a `null` en el tipo y recomposición selectiva.

## Parte 3 · Multiplataforma, híbridas y PWA

Un solo código para varias plataformas, y la web convertida en app.

### 04. Multiplataforma: Flutter, React Native, Kotlin Multiplatform y .NET MAUI

Dibujar todo con su propio motor, usar componentes nativos o compartir solo la lógica.

- Tres estrategias: dibujar con su propio motor, usar componentes nativos o compartir solo la lógica
- Flutter y Dart: todo es un widget
- React Native: JavaScript con componentes nativos y la nueva arquitectura
- Kotlin Multiplatform: lógica compartida e interfaz nativa o compartida
- .NET MAUI: C# en el teléfono
- Acceso al hardware: canales de plataforma y módulos nativos
- Rendimiento, tamaño de la app y madurez del ecosistema

**Laboratorios**

- El mismo widget de la tarjeta de un producto en Flutter y en React Native, lado a lado
- El árbol de widgets de Flutter: cambia un estado y mira qué se reconstruye

**Lo que te llevas:** Compartir código hasta donde la experiencia nativa lo permite.

### 05. Híbridas y PWA

Cordova, Ionic y Capacitor; Service Workers, manifiesto e instalación.

- La web dentro de una app: el *WebView*
- Cordova y PhoneGap: el puente hacia el hardware
- Ionic y Capacitor
- PWA: el manifiesto y la instalación
- Service Workers: interceptar peticiones y guardar en caché
- Estrategias de caché: primero la caché, primero la red y obsoleto mientras revalida
- Lo que una PWA todavía no puede hacer en iOS y en Android

**Laboratorios**

- Una PWA que funciona sin conexión: activa el modo avión y mira qué responde el Service Worker
- Elige la estrategia de caché para cada recurso y mira el resultado con red lenta

**Lo que te llevas:** El Service Worker como intermediario entre la app y la red.

## Parte 4 · La app por dentro

Lo que pasa cuando la app vive en un teléfono real: el sistema la pausa, la red falla y el código tiene que ordenarse.

### 06. Ciclo de vida, permisos y notificaciones

Cuándo el sistema pausa o cierra la app, cómo pedir permisos y cómo llegan las notificaciones.

- El ciclo de vida en iOS y en Android: activa, en segundo plano, suspendida y cerrada
- Guardar y restaurar el estado cuando el sistema cierra la app
- Cambios de configuración: girar la pantalla y cambiar el idioma
- Permisos en tiempo de ejecución: pedir en contexto y aceptar el «no»
- Trabajo en segundo plano y sus límites
- Notificaciones locales y *push*: APNs y FCM
- Enlaces profundos (*deep links*)

**Laboratorios**

- Un teléfono simulado: manda la app al fondo, gíralo o ciérrala por memoria y mira cada estado del ciclo de vida
- El recorrido de una notificación *push* de «tu pedido salió» desde el servidor hasta la pantalla

**Lo que te llevas:** Diseñar para que el sistema pueda cerrar la app en cualquier momento.

### 07. Datos en el móvil: almacenamiento, offline-first y sincronización

Guardar en el teléfono, funcionar sin red y sincronizar con la API cuando vuelve la señal.

- Dónde guardar: preferencias, archivos y bases locales (SQLite, Room, Core Data)
- Consumir APIs con los lineamientos de referencia: el sobre de respuesta, los errores con `traceId` y la paginación (el diseño de la API está en Backend y APIs)
- Red móvil: latencia, cortes y reintentos con clave de idempotencia
- Offline-first: la base local como fuente de verdad
- Cola de cambios pendientes y sincronización
- Conflictos: el último gana, fusionar o preguntar
- Datos en tiempo real y en segundo plano

**Laboratorios**

- Sincronización con conflictos: edita el mismo pedido en dos teléfonos sin red, reconéctalos y elige la estrategia
- Un carrito que se agrega en modo avión y se envía al volver la señal, sin duplicar el pedido

**Lo que te llevas:** Repositorio con offline-first: la pantalla lee de la base local y la sincronización trabaja aparte.

### 08. Patrones de arquitectura móvil

MVC, MVP, MVVM, MVI, BLoC, arquitectura limpia, repositorio y coordinadores de navegación.

- El controlador masivo: por qué el MVC de las primeras apps no alcanzó
- MVP: la vista pasiva
- MVVM: estado observable y la vista que se enlaza
- MVI: intenciones, un solo estado y flujo unidireccional
- BLoC en Flutter: eventos que entran y estados que salen
- Arquitectura limpia en móvil y el repositorio
- Coordinadores de navegación
- Inyección de dependencias en móvil (los patrones GoF están en Ingeniería de software)

**Laboratorios**

- El mismo flujo de «agregar al carrito» en MVVM y en BLoC: sigue el evento hasta la pantalla
- Un depurador de MVI: retrocede en el tiempo por los estados de la pantalla

**Lo que te llevas:** MVVM, MVI y BLoC: estado único, flujo unidireccional y repositorio.

## Parte 5 · Seguridad y publicación

Proteger los datos del usuario, probar la app y llevarla a la tienda.

### 09. Seguridad móvil

Almacenamiento seguro, *pinning* de certificados, autenticación en la app y OWASP MASVS.

- El teléfono en manos de otro: lo que un atacante puede ver
- Almacenamiento seguro: Keychain y Keystore
- Iniciar sesión desde la app: OAuth con PKCE y biometría (OAuth y JWT a fondo están en Backend y APIs)
- *Pinning* de certificados
- Secretos en el código y el tráfico que se puede leer
- Ofuscación, detección de *root* y *jailbreak*, y sus límites
- OWASP MASVS y MASTG (el cifrado y la privacidad están en Protección de datos)

**Laboratorios**

- Abre un paquete de app simulado y encuentra el secreto que el desarrollador dejó dentro
- Un ataque de intermediario con y sin *pinning* de certificados

**Lo que te llevas:** No confiar en el dispositivo: los secretos y las reglas viven en el servidor.

### 10. Pruebas y publicación

Pruebas de widgets y de interfaz, firmas, tiendas, revisión y actualizaciones.

- Qué probar en una app (la pirámide de pruebas está en Ingeniería de software)
- Pruebas de widgets y de componentes
- Pruebas de interfaz: XCUITest, Espresso y Maestro
- Firmar la app: certificados, perfiles y claves
- App Store y Google Play: fichas, revisión y motivos comunes de rechazo
- Pruebas con usuarios: TestFlight y pistas de prueba
- Publicación por etapas, actualizaciones forzadas y reportes de fallos (el pipeline está en DevOps)

**Laboratorios**

- El recorrido de una app hasta la tienda: arma la ficha, firma, súbela y responde a un rechazo
- Publicación por etapas: sube el porcentaje de usuarios y detén el lanzamiento cuando suben los fallos

**Lo que te llevas:** Publicar por etapas y medir antes de llegar a todos.

### 11. Prompts para generar una app móvil de producción

Qué pedirle a un asistente de IA para que la app funcione sin red, sea accesible, segura y pase la revisión de la tienda, y no sea una demo.

- Lo que separa una demo de una app que se publica: estados de carga y error, sin conexión, accesibilidad, rendimiento, seguridad y tienda
- El archivo de instrucciones de la app: arquitectura, flujo de datos, plataforma, convenciones y comandos (el método general está en Ingeniería de software)
- Prompt para el esqueleto: módulos por funcionalidad, navegación, inyección de dependencias y configuración por entorno
- Prompt para una pantalla completa: estados vacío, cargando, error y sin conexión, accesibilidad y textos traducibles
- Prompt para los datos: caché local, sincronización, reintentos y conflictos
- Prompt para la seguridad: almacenamiento seguro, OAuth con PKCE y ningún secreto dentro del paquete
- Prompt para calidad y publicación: pruebas, reportes de fallos, analítica, permisos justificados y ficha de la tienda
- Revisar lo generado en el simulador: la lista de criterios antes de subir a la tienda

**Laboratorios**

- La misma pantalla con un prompt corto y con uno completo, en el teléfono simulado: ponlo en modo avión, agranda la letra y activa el lector de pantalla
- Criterios de la tienda: marca lo que generó cada prompt y mira los motivos de rechazo que quedan

**Prácticas**

- Pide a un asistente la pantalla «mis pedidos» con el prompt del capítulo y córrela en el emulador sin red. Qué observar: qué estados mostró solo y cuáles tuviste que pedir

**Lo que te llevas:** Una pantalla no está terminada hasta que funciona sin red, con letra grande y ante un error del servidor.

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

---

# iOS nativo: Swift y SwiftUI

*Esteban Arango tiene que escribir la pantalla principal de la app de Tienda Ejemplo para el iPhone de Renata Ortiz: el catálogo y el detalle de su pedido 59521. Este capítulo da lo justo de Swift para leer y escribir esa pantalla (constantes, opcionales, structs, clases, protocolos y async/await), la arma en SwiftUI como una función del estado, la conecta a la API de pedidos con URLSession y muestra qué herramientas de Apple hacen falta, cuánto cuestan y qué vas a encontrar escrito en UIKit.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aplicaciones-moviles/02-ios.html.

## Xcode, el simulador y la cuenta de desarrollador

Esteban Arango ya tiene la API de pedidos que hizo Diego Paz en [Backend y APIs](https://aaramirez.github.io/backend/14-lineamientos.html) y el panel web de Olga Montoya en [Frontend](https://aaramirez.github.io/frontend/05-consumir-apis.html). Ahora le toca la app de Tienda Ejemplo para iPhone, la que Renata Ortiz, la clienta 1042 de Quito, abre para ver el catálogo y seguir su pedido 59521. El [capítulo 1](https://aaramirez.github.io/aplicaciones-moviles/01-panorama.html) comparó las cuatro formas de llegar al teléfono; este escribe la misma pantalla del modo nativo de Apple, y el [capítulo 3](https://aaramirez.github.io/aplicaciones-moviles/03-android.html) la escribe para Android.

> **Imagínalo así.** Piensa en un taller de costura que trabaja para una sola marca de ropa. La marca le da las máquinas, los moldes y la etiqueta, y solo cose con esas máquinas, en su propio local. Puedes coser una prenda para ti sin pagar nada, pero para venderla en las tiendas de la marca necesitas un contrato anual, y cada prenda pasa por una inspección antes de llegar al estante. Hacer apps para iPhone se parece mucho: Apple pone las herramientas, el lugar donde corren y la tienda.

La herramienta es **Xcode**, el **entorno de desarrollo integrado** (*IDE, integrated development environment*) de Apple: editor, compilador, diseñador de pantallas, depurador y el **simulador** (*Simulator*), que corre un iPhone virtual dentro de la Mac. Es gratis, pero **Xcode solo corre en macOS**. No hay versión para Windows ni para Linux, y para compilar una app de iPhone hace falta una Mac. A diciembre de 2026, la versión estable es **Xcode 27.2**, que trae **Swift 6.4** y el SDK de iOS 27, y pide **macOS Tahoe 26.6 o más nuevo**, según la tabla de versiones de Apple.

El lenguaje, **Swift**, es otra cosa: Apple lo presentó en 2014 y lo publicó como código abierto el 3 de diciembre de 2015. Hoy hay compiladores oficiales para macOS, Linux y Windows en swift.org, donde la versión vigente es la 6.4.3. Sirven para programas de terminal y servidores, no para apps de iPhone: lo que dibuja la pantalla (SwiftUI y UIKit) solo existe en las plataformas de Apple. Por eso las prácticas de este capítulo corren Swift sin interfaz en el navegador, y la pantalla queda como código para leer y para probar en Xcode si tienes una Mac.

*Diagrama: **Del código al teléfono: la cadena de Xcode.** De izquierda a derecha, todo dentro de una franja que dice «macOS: Xcode 27 pide macOS Tahoe 26.6 o más nuevo». Los archivos `.swift` entran al compilador de Swift con el SDK de iOS 27 (SwiftUI y UIKit) y salen como un paquete `.app`. De ahí parten tres caminos. Arriba, el simulador en la misma Mac, sin firma ni cuenta. Al medio, la firma con una cuenta gratuita (el «Personal Team») hacia tu propio iPhone, con sus límites: hasta 3 dispositivos y perfiles que vencen a los 7 días. Abajo, la firma con el Apple Developer Program, 99 USD por año, hacia App Store Connect, TestFlight y la App Store, con la revisión de Apple en el camino.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/02-ios.html#02-diagrama-1))

La app no se instala en un iPhone así nomás: va **firmada**, con un certificado y un **perfil de aprovisionamiento** (*provisioning profile*) que dice qué app puede correr en qué teléfonos. Hay dos niveles de cuenta, y conviene saber cuál necesitas antes de pagar nada:

- **Cuenta gratuita.** Con tu cuenta de Apple de siempre, Xcode crea un «Personal Team» y puedes instalar la app en tu propio iPhone. Según la página de Apple que compara las membresías (consultada el 4 de diciembre de 2026), registras hasta 3 dispositivos y 10 identificadores de app, y los perfiles vencen a los 7 días: después, recompilas e instalas de nuevo. Sirve para aprender y para probar en tu teléfono.
- **Apple Developer Program.** Cuesta **99 USD por año** (o su equivalente en moneda local; 299 USD el programa para empresas que distribuyen solo a sus empleados). Es lo que hace falta para publicar en la App Store, invitar probadores con TestFlight y usar funciones como las notificaciones *push*. Las organizaciones sin fines de lucro, las instituciones educativas acreditadas y los gobiernos pueden pedir la exención del pago.

Desde el 28 de abril de 2026, toda app que se sube a App Store Connect debe compilarse con Xcode 26 o más nuevo y el SDK de iOS 26, aunque puede seguir funcionando en teléfonos más viejos. Hasta dónde llega depende del **destino mínimo** (*minimum deployment target*). Xcode 27 acepta desde iOS 15, pero la app de Tienda Ejemplo pide **iOS 17**, porque la macro `@Observable` que usa su modelo llegó con esa versión. Firmar, subir a la tienda y pasar la revisión es tema del [capítulo 10](https://aaramirez.github.io/aplicaciones-moviles/10-pruebas-y-publicacion.html).

### Práctica (en la terminal): Revisa la cadena de Apple en tu Mac

Solo si tienes una Mac con Xcode instalado (desde la Mac App Store). Si no la tienes, lee lo que esperamos que veas y sigue con la práctica siguiente, que corre en cualquier sistema. Ninguno de estos comandos cambia nada.

```
# macOS
xcode-select -p
swift --version
xcrun simctl list devices available
xcrun simctl help
```

1. El primero dice qué Xcode usan las herramientas de la terminal.
2. El segundo, qué versión de Swift trae.
3. El tercero lista los iPhone y iPad simulados que puedes arrancar, cada uno con su identificador.
4. El cuarto muestra todos los subcomandos de `simctl`, la herramienta de Xcode que controla el simulador desde la terminal.

**Qué observar:** con Xcode 27, `xcode-select -p` responde `/Applications/Xcode.app/Contents/Developer` y `swift --version` dice `Apple Swift version 6.4` seguido de un número de compilación. La lista de dispositivos sale agrupada por versión de iOS (por ejemplo, `-- iOS 27.2 --`) con cada modelo, su identificador entre paréntesis y su estado, casi siempre `(Shutdown)`. Si `xcode-select -p` responde `/Library/Developer/CommandLineTools`, tienes solo las herramientas de línea de comandos: `swift` funciona, pero `simctl` no, porque viene solo con Xcode.

## Swift en lo justo: `let` y `var`, opcionales, structs, clases y protocolos

Si vienes de JavaScript, Swift se lee rápido: llaves, funciones, *closures* y `async`/`await`. La gran diferencia es que es un lenguaje con **tipos estáticos** (*static typing*): cada valor tiene un tipo conocido al compilar, y el compilador se niega a compilar lo que no cuadra, en lugar de que falle en el teléfono de Renata. La mayoría de las veces no escribes el tipo: Swift lo **infiere** (*type inference*) del valor.

```
let pedidoId = 59521            // let: constante. Swift infiere Int
var cantidad = 1                // var: variable
cantidad += 1                   // bien
// pedidoId = 60234             // error al compilar: let no se puede cambiar
let total: Double = 173.70      // el tipo también se puede escribir
```

`let` es como `const` de JavaScript y `var`, como `let`. La costumbre en Swift es usar `let` siempre y pasar a `var` solo cuando el compilador lo pide.

### Opcionales: la caja que puede venir vacía

En JavaScript, cualquier variable puede ser `undefined` o `null`, y te enteras cuando el programa intenta leerla. En Swift, un `String` siempre tiene texto y un `Int` siempre tiene un número. Si un valor puede faltar, su tipo lo dice: un **opcional** (*optional*), escrito con `?`. `Int?` significa «un `Int` o nada», y la nada se escribe `nil`. Para el compilador, `Int?` es otro tipo, una caja que puede venir vacía, y no te deja sumarlo con un `Int` sin abrirla.

*Diagrama: **Un opcional es una caja.** A la izquierda, el tipo `Int?` con sus dos casos: una caja con el valor 10 (`.some(10)`) y una caja vacía (`nil`). A la derecha, una tabla con las cinco formas de abrirla, cada una con lo que pasa si hay valor y si no lo hay: `if let` entra con el valor o va al `else`; `guard let` sigue con el valor o sale temprano; `??` usa el valor o el que diste por omisión; `?.` sigue la cadena o devuelve `nil` sin fallar; `!` usa el valor o detiene el programa, en naranja. Abajo, la regla: el compilador no te deja usar un `Int?` como si fuera un `Int`.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/02-ios.html#02-diagrama-2))

Hay cinco formas de abrir la caja, y todas aparecen en el código de la app:

```
// 1. if let: si hay valor, entra con él
if let descuento = producto.descuento {
    print("\(descuento) % menos")
}
// 2. guard let: si no hay valor, sale; después, pedido ya no es opcional
guard let pedido = pedidoGuardado else { return }
// 3. ??: un valor por omisión
let porcentaje = producto.descuento ?? 0
// 4. ?.: sigue solo si hay valor; si no, da nil
let letra = pedidoGuardado?.lineas.first?.nombre
// 5. !: «confía en mí»; si es nil, el programa se detiene
let id = Int("59521")!
```

La quinta, el `!`, es la única peligrosa. `Int("pedido-59521")` devuelve `nil` porque el texto no es un número, y `Int("pedido-59521")!` detiene la app con *Fatal error: Unexpectedly found nil while unwrapping an Optional value*. En el teléfono, Renata ve que la app se cierra de golpe. Se usa solo cuando un `nil` sería un error de programación que conviene descubrir enseguida, nunca con datos que llegan de la red o de la persona.

> **Laboratorio interactivo: Opcionales en Swift: desenvuelve un valor de cada forma y mira cuándo falla**
>
> Elige qué valor llega: el descuento de la Olla modelo E (10), el de la Cafetera modelo A (`nil`), `Int("59521")` o `Int("pedido-59521")`. Después, elige la forma de abrir la caja: `if let`, `guard let`, `??`, `?.` o `!`. Mira el código, la salida en la consola y el teléfono. También puedes usarlo sin abrirlo, para ver qué dice el compilador. La tabla de abajo resume las seis opciones con el valor que elegiste. Simulado en JavaScript con las mismas salidas que da `practica/opcionales.swift` en Swift 6.4.3.
>
> Los mensajes de error son los de Swift 6.4.3, copiados de SwiftFiddle.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-moviles/02-ios.html#02-lab-2

### Structs, clases y protocolos

Swift tiene dos formas de definir un tipo con datos, y la diferencia importa en la interfaz. Un **struct** (*structure*, estructura) es un **tipo de valor** (*value type*): al asignarlo o pasarlo a una función se copia, y cambiar la copia no toca el original. Una **clase** (*class*) es un **tipo de referencia** (*reference type*): asignarla copia la dirección, y todos los que la tienen ven los mismos cambios, como un objeto de JavaScript.

```
struct Producto: Decodable, Identifiable, Hashable {
    let productoId: Int
    let sku: String
    let nombre: String
    let categoria: String
    let precio: Dinero

    var id: Int { productoId }      // propiedad calculada: Identifiable pide un id
}
```

Los datos que llegan de la API son structs: `Producto`, `Pedido`, `LineaDePedido` y `Dinero`, en `cap02_ios/TiendaEjemplo/Modelos.swift`. Como se copian, nadie los cambia por debajo de la pantalla. Las clases quedan para lo que tiene identidad y vive mientras la pantalla existe, como el modelo del catálogo, que veremos en la sección del estado.

Lo que va después de los dos puntos son **protocolos** (*protocols*): una lista de lo que un tipo promete saber hacer, como las interfaces de TypeScript. `Decodable` promete que el tipo se puede construir desde JSON, e `Identifiable`, que cada valor tiene un `id` estable. `Hashable` promete que se puede comparar y usar como clave. Lo poderoso es que, para un struct cuyas propiedades ya son `Decodable`, el compilador **escribe solo** el código que lee el JSON: cada propiedad se llena con la clave del mismo nombre. Así de corto queda el sobre de los lineamientos:

```
struct Sobre<Contenido: Decodable>: Decodable {
    let data: Contenido                 // { "data": ... }
}
let pedido = try JSONDecoder().decode(Sobre<Pedido>.self, from: datos).data
```

`Sobre<Contenido>` es un **genérico** (*generic*): el mismo sobre sirve para un `Pedido`, para un `[Producto]` (una lista) o para cualquier otro tipo `Decodable`. Si el JSON no trae una propiedad que no es opcional, o trae un texto donde se esperaba un número, `decode` lanza un error en lugar de dejar un hueco. El precio viaja como texto, `"13.90"`, y se guarda como `String`, porque un `Double` no representa exactamente 0,1 y en plata no se redondea a ojo; `Dinero.texto` lo convierte a `Decimal` para mostrarlo con el formato del teléfono.

### Práctica (en la terminal): Lo que recibe la app: el JSON, el sobre y el contrato

Vas a levantar la API de pedidos del proyecto, pedir con `curl` el mismo JSON que decodifica la app de iOS y correr la prueba que compara `Modelos.swift` con la API. Funciona en cualquier sistema con Node 22.18 o más nuevo, sin Xcode y sin `npm install`. En una terminal:

```
# Windows (PowerShell)
curl.exe -L -o tienda-movil.zip https://aaramirez.github.io/aplicaciones-moviles/tienda-movil.zip
tar -xf tienda-movil.zip
cd tienda-movil
npm run api

# macOS y Linux
curl -L -o tienda-movil.zip https://aaramirez.github.io/aplicaciones-moviles/tienda-movil.zip
unzip tienda-movil.zip
cd tienda-movil
npm run api
```

Deja esa terminal abierta. En otra, desde `tienda-movil`:

```
# Windows (PowerShell)
curl.exe -s http://localhost:8000/api/v1/pedidos/59521
curl.exe -s -i http://localhost:8000/api/v1/pedidos/99999
node --test cap02_ios/contrato.test.mjs

# macOS y Linux
curl -s http://localhost:8000/api/v1/pedidos/59521
curl -s -i http://localhost:8000/api/v1/pedidos/99999
node --test cap02_ios/contrato.test.mjs
```

1. En la respuesta del 59521, busca cada propiedad de `struct Pedido` en `cap02_ios/TiendaEjemplo/Modelos.swift`.
2. En la del 99999, compara el `traceId` del cuerpo con la cabecera `X-Trace-Id` y con la línea que anotó la terminal de la API.
3. Abre `Modelos.swift`, cambia `let nombre: String` de `Producto` por `let name: String`, guarda y vuelve a correr la prueba. Deshaz el cambio al terminar.
4. Detén la API con Ctrl+C.

**Qué observar:** el pedido llega dentro de `{"data": …}` con `"pedidoId":59521`, `"clienteId":1042`, `"estado":"entregado"`, dos líneas (1 «Reloj de pared modelo C» a `"13.90"` y 2 «Parlante modelo D» a `"79.90"`) y `"total":{"monto":"173.70","moneda":"USD"}`: los montos son texto. El 99999 responde `404 Not Found` con `{"error":{"codigo":"pedido-no-encontrado","mensaje":"No existe el pedido 99999."},"traceId":"…"}`, el mismo valor de 16 caracteres que trae `X-Trace-Id` (cambia en cada petición). La prueba termina con `ℹ tests 5` y `ℹ pass 5`. Con `name` en lugar de `nombre`, fallan tres y la de los productos lista `data[0].name: falta (keyNotFound)`, una línea por producto: Swift espera `name` y el JSON trae `nombre`. Es el error que `JSONDecoder` le habría dado a la app en el teléfono, encontrado antes en tu computadora.

## `async`/`await` en Swift

Pedir el catálogo tarda: unos milisegundos en el wifi de la casa, varios segundos en una red celular con poca señal (por qué, está en [Cómo funciona un telco](https://aaramirez.github.io/telco/24-la-red-movil.html)). Mientras tanto, la pantalla tiene que seguir respondiendo: si el hilo principal, el que dibuja y atiende los toques, se queda esperando la red, la app se congela.

> **Imagínalo así.** En un restaurante, el mesero toma tu pedido, lo deja en la cocina y sigue atendiendo otras mesas. No se queda parado frente a la estufa. Cuando el plato está listo, alguien lo avisa y el mesero vuelve a tu mesa a seguir donde estaba. `await` es el momento en que el mesero deja el pedido en la cocina: la función se pausa, el hilo queda libre para otras mesas, y cuando llega la respuesta la función retoma en la línea siguiente.

Swift tiene `async`/`await` desde la versión 5.5 (2021), con la misma idea que JavaScript ([el curso de JavaScript](https://aaramirez.github.io/javascript/temario.html) explica las promesas) y tres diferencias que se notan al escribir. Primero, una función que puede fallar lo declara con **`throws`**, y quien la llama escribe **`try`**: el compilador no deja ignorar un error. Segundo, una función `async` solo se llama desde otra `async` o desde una **tarea** (*Task*), que es la puente entre el código de siempre y el asíncrono. Tercero, el compilador de Swift 6 revisa que dos tareas no toquen los mismos datos a la vez, la llamada **seguridad ante carreras de datos** (*data-race safety*), y marca como error lo que en JavaScript sería un problema que aparece una vez cada mil.

El cliente de la app, en `ClienteAPI.swift`, es el único lugar que habla HTTP, como el `comun/api.js` del proyecto en JavaScript. Usa **`URLSession`**, la biblioteca de red que trae iOS, con su función asíncrona `data(for:)`:

```
private func pedir<T: Decodable>(_ ruta: String) async throws -> T {
    var peticion = URLRequest(url: base.appending(path: ruta))
    peticion.setValue("application/json", forHTTPHeaderField: "Accept")
    let datos: Data
    let respuesta: URLResponse
    do {
        // aquí se suspende
        (datos, respuesta) = try await sesion.data(for: peticion)
    } catch {
        throw ErrorDeApi.sinConexion    // sin red o servidor apagado
    }
    let estado = (respuesta as? HTTPURLResponse)?.statusCode ?? 0
    guard (200..<300).contains(estado) else {
        let sobre = try? JSONDecoder().decode(SobreDeError.self, from: datos)
        throw ErrorDeApi(
            estado: estado,
            codigo: sobre?.error.codigo ?? "error-desconocido",
            mensaje: sobre?.error.mensaje ?? "El servidor respondió \(estado).",
            traceId: sobre?.traceId)
    }
    return try JSONDecoder().decode(Sobre<T>.self, from: datos).data
}
```

Como `fetch`, `URLSession` solo lanza un error cuando no hay respuesta, no ante un `404` o un `503`. Por eso el cliente revisa el código de estado y convierte el cuerpo del error en un **`ErrorDeApi`** con el `codigo` para que el programa decida, el `mensaje` para Renata y el `traceId` para que soporte encuentre la línea en el registro de Diego. El `try?` es otro uso del opcional: si el cuerpo no es el sobre (un proxy que respondió HTML), da `nil` y el error sale con valores genéricos. Qué hacer con cada código, cuándo reintentar y con qué clave de idempotencia es tema del [capítulo 7](https://aaramirez.github.io/aplicaciones-moviles/07-datos-sin-conexion.html) y, del lado web, de [Frontend](https://aaramirez.github.io/frontend/05-consumir-apis.html).

*Diagrama: **Pedir el catálogo con `async`/`await`.** Cinco participantes: la vista, el modelo del catálogo (en el actor principal), `ClienteAPI`, `URLSession` y la API de pedidos. ① Al aparecer la pantalla, `.task` llama a `await modelo.cargar()`; el modelo pone `cargando = true` y la vista muestra «Cargando productos…». ② El modelo llama a `try await api.productos()`. ③ El cliente llama a `try await sesion.data(for:)`; desde aquí la función está suspendida (franja verde) y el hilo principal sigue dibujando. ④ `URLSession` manda `GET /api/v1/productos`. ⑤ La API responde `200` con `{"data": [...]}` y diez productos. ⑥ El cliente decodifica `Sobre<[Producto]>` y devuelve la lista. ⑦ El modelo guarda los productos y pone `cargando = false`, y la vista se vuelve a dibujar con la lista. Abajo, en naranja, el otro final: un `404` o un `503` con `{"error": …, "traceId"}` se convierte en `throw ErrorDeApi`, el modelo lo guarda en `error` y la vista muestra el mensaje, el código para soporte y «Reintentar».* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/02-ios.html#02-diagrama-3))

¿Quién llama a la primera función `async`? En SwiftUI, el modificador **`.task`**: arranca una tarea cuando la vista aparece y **la cancela sola** cuando desaparece. Si Renata sale de la pantalla antes de que llegue el catálogo, la petición se cancela y nadie escribe en una pantalla que ya no existe, el mismo problema que en React resuelve la limpieza de un efecto.

Para pedir dos cosas a la vez, **`async let`** arranca las tareas juntas y el `await` espera a la más lenta. Es la **concurrencia estructurada** (*structured concurrency*): las tareas hijas no pueden sobrevivir a la función que las creó, y si una falla, las demás se cancelan.

```
async let productos = api.productos()
async let pedido = api.pedido(59521)
let (lista, detalle) = try await (productos, pedido)   // espera a las dos
```

### Práctica (en el navegador): Opcionales y async/await en SwiftFiddle

SwiftFiddle (`swiftfiddle.com`) es un sitio público que compila y corre Swift en un servidor con Linux. No pide cuenta. No tiene SwiftUI ni el simulador, pero sirve para todo lo que no dibuja pantallas. Necesitas el proyecto `tienda-movil` de la práctica anterior, o abrir los archivos en el navegador.

1. Abre `https://swiftfiddle.com`, borra el ejemplo del editor, pega el contenido de `cap02_ios/practica/opcionales.swift` y toca **Run**.
2. Al final del archivo, quita las dos barras de `// let roto = Int("pedido-59521")!` y vuelve a tocar **Run**.
3. Reemplaza todo por `cap02_ios/practica/async.swift` y toca **Run**. Después, cambia los 500 ms de `pedirPedido` por 2000 y vuelve a correrlo.

**Qué observar:** arriba, la terminal dice qué compilador usó (en diciembre de 2026, `Swift version 6.4.3`). Los opcionales imprimen cinco líneas, de `1. if let: Olla modelo E tiene 10 % de descuento` a `Int("pedido-59521") da nil; con ! el programa se detendría aquí`. Con la línea del `!` descomentada, el programa imprime todo lo anterior y se detiene con `Fatal error: Unexpectedly found nil while unwrapping an Optional value` y un volcado de registros: es el cierre de golpe que vería Renata. El de `async` imprime `En serie: … en unos 800 ms`, `En paralelo: … en unos 500 ms` y `Error: pedido-no-encontrado. Si llamas a soporte, dicta este código: 9daa37e51b591d75`. Con 2000 ms, en serie da unos 2300 y en paralelo unos 2000: con `async let` el tiempo total es el de la más lenta, no la suma.

## SwiftUI: la interfaz como función del estado (la idea viene de React; su historia está en Aplicaciones web)

Durante once años, las pantallas de iPhone se escribieron con UIKit: código que crea cada elemento y lo cambia a mano cuando algo pasa. En 2019 Apple presentó **SwiftUI**, una **interfaz declarativa** (*declarative UI*): describes cómo se ve la pantalla para un estado dado, y el sistema se encarga de cambiarla cuando el estado cambia. La idea, `interfaz = f(estado)`, es la misma de React, y cómo llegó la web hasta ahí está en [Aplicaciones web](https://aaramirez.github.io/aplicaciones-web/12-react.html).

> **Imagínalo así.** Una partitura no le dice al músico «levanta el dedo, ahora bájalo»: dice qué nota suena en cada compás, y el músico se encarga de los movimientos. Si el compositor cambia una nota, no reescribe las instrucciones de las manos, cambia la partitura. En UIKit escribes los movimientos de las manos. En SwiftUI escribes la partitura, y el sistema toca.

Una pantalla de SwiftUI es un struct que cumple el protocolo **`View`** y tiene una propiedad, `body`, que devuelve qué mostrar. Las vistas se arman unas dentro de otras y se ajustan con **modificadores** (*modifiers*), funciones que devuelven una vista nueva con algo cambiado:

```
struct FilaDeProducto: View {
    let producto: Producto

    var body: some View {
        HStack {                        // en fila, de izquierda a derecha
            VStack(alignment: .leading) {           // en columna
                Text(producto.nombre)
                Text(producto.categoria)
                    .font(.caption)                 // un modificador
                    .foregroundStyle(.secondary)    // otro, sobre el anterior
            }
            Spacer()                    // empuja el precio a la derecha
            Text(producto.precio.texto)
        }
    }
}
```

`some View` quiere decir «alguna vista concreta que el compilador conoce, aunque no la escribas». `HStack`, `VStack`, `Text` y `Spacer` no son elementos en pantalla: son structs livianos que describen la pantalla. SwiftUI llama a `body` cada vez que cambia algo que `body` leyó, compara la descripción nueva con la anterior y toca en pantalla solo lo que cambió. Por eso `body` tiene que ser rápido y sin efectos: nada de pedir datos a la red ni de cambiar estado ahí. Para eso están `.task` y los botones.

*Diagrama: **La interfaz como función del estado.** A la izquierda, una caja con el estado del catálogo: `productos`, `cargando`, `error` y `busqueda`. Una flecha lo lleva a `body`, dibujada como una función. De `body` sale el árbol de vistas que describe la pantalla: `NavigationStack` y, dentro, `List` con dos secciones, «Mis pedidos» y «Productos», y una `FilaDeProducto` por cada producto visible. SwiftUI compara ese árbol con el anterior y actualiza el teléfono de la derecha. Abajo, el ciclo cerrado en gris: un toque de Renata o una respuesta de la red cambian el estado y `body` se vuelve a calcular. En una franja aparte, UIKit para comparar: el código recibe los datos y ordena a mano `tableView.reloadData()`.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/02-ios.html#02-diagrama-4))

Para ver el diseño mientras escribes, Xcode trae el **lienzo de vista previa** (*canvas*, *preview*). La macro `#Preview` al final de cada archivo le dice qué mostrar, y cada cambio del código se ve al instante, sin arrancar el simulador. El laboratorio de la sección siguiente simula ese lienzo.

## Estado y flujo de datos: `@State`, `@Binding` y objetos observables

Si `body` es una función del estado, la pregunta es dónde vive el estado y quién puede cambiarlo. SwiftUI responde con **envoltorios de propiedad** (*property wrappers*), las palabras con `@` delante de una propiedad, que le dicen al sistema «vigila esto y redibuja a quien lo lea».

**`@State`** es estado que le pertenece a la vista. El detalle del pedido, en `DetalleDePedidoView.swift`, guarda ahí el pedido y el error:

```
struct DetalleDePedidoView: View {
    let pedidoId: Int
    var api = ClienteAPI()
    @State private var pedido: Pedido?          // nil mientras carga
    @State private var error: ErrorDeApi?

    var body: some View {
        Group {
            if let pedido {
                List { /* las líneas y el total */ }
            } else if let error {
                ErrorDeCargaView(titulo: "No pudimos abrir el pedido", error: error) {
                    Task { await cargar() }
                }
            } else {
                ProgressView("Cargando el pedido \(String(pedidoId))…")
            }
        }
        .navigationTitle("Pedido \(String(pedidoId))")
        .task(id: pedidoId) { await cargar() }
    }
}
```

Como la vista es un struct que SwiftUI crea y descarta muchas veces, `@State` guarda el valor fuera de ella y se lo devuelve en cada `body`. Va `private` porque nadie de afuera debería tocarlo. Fíjate en los opcionales: `pedido` es `nil` mientras carga, y el `if let` elige qué mostrar. Y en el `String(pedidoId)`: dentro de `Text` y `navigationTitle` un número se formatea con el idioma del teléfono, y sin el `String()` el título diría «Pedido 59.521».

**`@Binding`** es una referencia de lectura y escritura a un estado que es de otra vista. Una vista hija que tiene que cambiar algo del padre, como un campo de texto o un interruptor, no recibe una copia del valor sino un enlace, y el padre se lo pasa con el signo de dólar delante. El campo de búsqueda de la lista es eso: `.searchable(text: $modelo.busqueda)`. Lo que Renata escribe va directo a `busqueda`, y la lista se filtra sola.

Cuando el estado es más grande o lo comparten varias vistas, va en una clase con la macro **`@Observable`** (iOS 17): un **modelo** que SwiftUI observa propiedad por propiedad. El catálogo vive en `CatalogoModelo.swift`:

```
@Observable
@MainActor
final class CatalogoModelo {
    private(set) var productos: [Producto] = []
    private(set) var cargando = true
    private(set) var error: ErrorDeApi?
    var busqueda = ""

    var visibles: [Producto] {          // derivado: no se guarda
        busqueda.isEmpty ? productos
            : productos.filter { $0.nombre.localizedStandardContains(busqueda) }
    }

    func cargar() async {
        cargando = true
        defer { cargando = false }
        do {
            productos = try await api.productos()
            error = nil
        } catch let e as ErrorDeApi {
            error = e
        } catch {
            self.error = .sinConexion
        }
    }
}
```

`@MainActor` pone al modelo en el **actor principal** (*main actor*), el del hilo que dibuja: el compilador garantiza que sus propiedades se cambian desde ahí, y el `await` del medio deja libre ese hilo mientras llega la respuesta. `private(set)` deja leer las propiedades desde afuera, pero solo cambiarlas desde adentro. La vista es dueña del modelo con `@State private var modelo = CatalogoModelo()`, y una vista hija que lo recibe y necesita enlaces usa **`@Bindable`**. Para algo que media app comparte, como la sesión de Renata, está el **entorno** (*environment*): se pone una vez arriba con `.environment(...)` y cualquier vista de abajo lo lee con `@Environment`.

Antes de iOS 17, lo mismo se escribía con el protocolo **`ObservableObject`**, cada propiedad marcada con `@Published` y las vistas con `@StateObject` y `@ObservedObject`. Lo vas a ver en casi todo el código escrito hasta 2023, y está en `CatalogoModeloAntiguo.swift` para que lo reconozcas. La diferencia no es solo de nombres. Con `ObservableObject`, cualquier cambio de un `@Published` avisa a **todas** las vistas que observan el objeto. Con `@Observable`, SwiftUI anota qué propiedades leyó cada `body` y redibuja solo las vistas que leyeron la que cambió. La guía de Apple para migrar de uno a otro lo presenta como la ventaja principal.

*Diagrama: **Quién es dueño de cada dato.** Tres columnas. En la primera, `@State`: la vista es dueña, como `DetalleDePedidoView` con su `pedido` y su `error`; nadie de afuera los ve. En la segunda, `@Binding`: una vista hija lee y escribe un dato que es del padre, como el campo de búsqueda con `$modelo.busqueda`; la flecha va en los dos sentidos. En la tercera, `@Observable`: un objeto que comparten varias vistas, `CatalogoModelo`, creado por `ListaDeProductosView` con `@State`, pasado a una hija con `@Bindable` o a toda la app con `.environment`. Abajo, la regla en gris: cada dato tiene un solo dueño, y los demás lo leen o reciben un enlace. A un costado, la versión anterior a iOS 17: `ObservableObject`, `@Published`, `@StateObject` y `@ObservedObject`.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/02-ios.html#02-diagrama-5))

> **Laboratorio interactivo: Un editor de SwiftUI simulado: cambia el estado y mira la vista recalcularse**
>
> A la izquierda, el código de la lista de productos con un carrito pequeño agregado. Cambia el estado: el resultado de la petición (cargando, error, vacío o lista), el texto de búsqueda o la cantidad del carrito. Mira el teléfono, las líneas del código que leen lo que cambió y cuántas veces se recalculó el `body` de cada vista. Cambia el modelo entre `@Observable` y `ObservableObject` y repite: con el primero, la insignia del carrito y la lista se redibujan por separado. Simulado en JavaScript, sin SwiftUI: sigue las reglas que documenta Apple para cada tipo de modelo.
>
> La lista es la de `ListaDeProductosView.swift` (en `cap02_ios`), simplificada y con una propiedad `enCarrito` agregada para el ejemplo.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-moviles/02-ios.html#02-lab-1

## Navegación y listas

**`List`** es la lista que se desliza, con el estilo de las listas de Ajustes. Recibe filas fijas o, con **`ForEach`**, una fila por elemento de una colección. Para saber qué fila es cuál cuando la lista cambia, `ForEach` pide que los elementos sean `Identifiable`, y por eso `Producto` tiene su `id`. List es perezosa: crea solo las filas que caben en pantalla, así que una lista de diez mil productos no crea diez mil filas.

La navegación entre pantallas se hace con **`NavigationStack`** (iOS 16), una **pila de navegación** (*navigation stack*): la pantalla raíz abajo, cada pantalla nueva encima, y la flecha de volver o el gesto desde el borde la quitan. Desde iOS 16 se navega por **valor**: un `NavigationLink(value:)` empuja un valor a la pila, y un `.navigationDestination(for:)` dice qué pantalla corresponde a cada tipo de valor. Su antecesora, `NavigationView`, está marcada como obsoleta en la documentación de Apple, con el aviso de usar `NavigationStack` o `NavigationSplitView`.

```
NavigationStack {
    contenido           // la lista, o cargando, o el error
        .navigationTitle("Tienda Ejemplo")
        .searchable(text: $modelo.busqueda, prompt: "Buscar productos")
        .task { await modelo.cargar() }
        .refreshable { await modelo.cargar() }   // tirar para recargar
        .navigationDestination(for: Producto.self) { producto in
            DetalleDeProductoView(producto: producto)
        }
        .navigationDestination(for: RutaDePedido.self) { ruta in
            DetalleDePedidoView(pedidoId: ruta.pedidoId)
        }
}
```

Y dentro de `contenido`, la lista con las dos secciones:

```
List {
    Section("Mis pedidos") {
        NavigationLink(value: RutaDePedido(pedidoId: 59521)) {
            Label("Pedido 59521", systemImage: "shippingbox")
        }
    }
    Section("Productos") {
        ForEach(modelo.visibles) { producto in
            NavigationLink(value: producto) { FilaDeProducto(producto: producto) }
        }
    }
}
```

*Diagrama: **La pila de navegación del pedido 59521.** A la izquierda, la lista de Tienda Ejemplo como pantalla raíz, con la fila «Pedido 59521» resaltada. Al tocarla, `NavigationLink(value: RutaDePedido(59521))` empuja ese valor a la pila (flecha hacia arriba); `.navigationDestination(for: RutaDePedido.self)` lo convierte en `DetalleDePedidoView`, que queda encima con las dos líneas y el total de 173,70 USD. La flecha de volver lo quita de la pila (flecha hacia abajo). Al costado, la pila como datos: `[]` en la raíz, `[RutaDePedido(59521)]` en el detalle. Abajo, en gris, la consecuencia: como la pila es un valor, un enlace profundo como `tiendaejemplo://pedidos/59521` solo tiene que ponerlo en ella (capítulo 6).* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/02-ios.html#02-diagrama-6))

Navegar por valor tiene otra ventaja. Si el `NavigationStack` recibe la pila como estado (`NavigationStack(path: $ruta)`), abrir el detalle desde afuera es agregar un valor a un arreglo. Así la notificación «Tu pedido 59521 salió» y el enlace `https://www.tienda.ejemplo.com/pedidos/59521` abren el detalle sin pasar por la lista; los enlaces profundos son del [capítulo 6](https://aaramirez.github.io/aplicaciones-moviles/06-ciclo-de-vida.html), y separar la navegación en un coordinador, del [capítulo 8](https://aaramirez.github.io/aplicaciones-moviles/08-patrones-moviles.html).

La lista muestra cuatro estados, igual que el panel de Olga: «Cargando productos…» con un `ProgressView`, el error con su mensaje y «Reintentar», un `ContentUnavailableView` cuando no hay productos o la búsqueda no encuentra nada, y la lista. Los textos de las vistas del sistema (`ProgressView`, `ContentUnavailableView`, la barra de búsqueda) ya vienen preparados para VoiceOver y para la letra grande; qué más hace falta para que la app sea accesible se trata en el [capítulo 11](https://aaramirez.github.io/aplicaciones-moviles/11-prompts-movil-produccion.html), y del lado web, en [Frontend](https://aaramirez.github.io/frontend/09-accesibilidad.html).

## UIKit: lo que todavía vas a encontrar en proyectos existentes

**UIKit** es el marco de interfaz con que se escribieron las apps de iPhone desde el SDK de 2008, en Objective-C primero y en Swift después. SwiftUI no lo reemplazó de un día para otro: muchas apps grandes siguen en UIKit, o mezclan las dos, y SwiftUI mismo usa UIKit por debajo en el iPhone.

La pieza central es el **controlador de vista** (*view controller*), una clase que maneja una pantalla. La lista de productos es un `UITableViewController`, en `cap02_ios/UIKit/ListaDeProductosViewController.swift`:

```
final class ListaDeProductosViewController: UITableViewController {
    private var productos: [Producto] = []
    private let api = ClienteAPI()

    override func viewDidLoad() {
        super.viewDidLoad()
        title = "Tienda Ejemplo"
        tableView.register(UITableViewCell.self, forCellReuseIdentifier: "fila")
        Task { await cargar() }
    }

    private func cargar() async {
        productos = (try? await api.productos()) ?? []
        tableView.reloadData()          // sin esta línea, la tabla no se entera
    }

    override func tableView(_ tableView: UITableView,
                            numberOfRowsInSection section: Int) -> Int {
        productos.count
    }
    // y tableView(_:cellForRowAt:) arma cada celda
}
```

El controlador es una clase con métodos del ciclo de vida que el sistema llama (`viewDidLoad`, `viewWillAppear`). La tabla no se deriva de los datos: pregunta cuántas filas hay y pide cada celda a su **fuente de datos** (*data source*), y cuando los datos cambian, el código tiene que avisarle con `reloadData()`. Olvidar esa línea es el error clásico: los datos están en memoria y la pantalla sigue vacía. Las pantallas se dibujaban en el editor visual de Xcode, los **storyboards** y archivos `.xib`, y se acomodaban con **Auto Layout**, un sistema de restricciones («este botón a 16 puntos del borde»).

|  | UIKit | SwiftUI |
|---|---|---|
| Desde | iPhone OS 2 (2008) | iOS 13 (2019) |
| Una pantalla es | una clase (`UIViewController`) | un struct (`View`) |
| Cuando cambian los datos | el código actualiza la vista (`reloadData()`) | `body` se recalcula solo |
| Diseño | storyboards, `.xib` o código, con Auto Layout | código, con `HStack`, `VStack` y la vista previa |
| Navegación | `UINavigationController` y `pushViewController` | `NavigationStack` y `NavigationLink(value:)` |
| Listas | `UITableView`, `UICollectionView` | `List`, `LazyVStack` |

Las dos conviven. **`UIHostingController`** mete una vista de SwiftUI dentro de una app de UIKit: el controlador de ejemplo abre así el detalle de un producto. En sentido contrario, **`UIViewRepresentable`** y **`UIViewControllerRepresentable`** envuelven un componente de UIKit para usarlo en SwiftUI, por ejemplo un mapa o una cámara que todavía no tiene versión en SwiftUI. Cómo ordenar el código de esas pantallas para que no termine todo en el controlador, el «controlador masivo» del MVC de las primeras apps, es el tema del [capítulo 8](https://aaramirez.github.io/aplicaciones-moviles/08-patrones-moviles.html).

> **En la práctica.** Las plantillas nuevas de Xcode ya empiezan en SwiftUI, y la documentación y los tutoriales de Apple también. En el mercado conviven tres situaciones. Las apps nuevas suelen escribirse en SwiftUI, con algún componente de UIKit envuelto donde SwiftUI no alcanza. Las apps con años de historia mantienen UIKit y escriben en SwiftUI las pantallas nuevas, con `UIHostingController`. Y las bibliotecas que dan soporte a muchas versiones de iOS siguen con `ObservableObject`, porque `@Observable` exige iOS 17. Y un detalle que se olvida: el iPhone de Renata no es la Mac. En el simulador, `localhost` es la Mac donde corre la API; en un teléfono de verdad, es el propio teléfono, y la app tiene que apuntar a la dirección pública de la API, con HTTPS.

## Lo que te llevas

**Interfaz declarativa con estado observable.** Para iOS nativo hace falta una Mac: Xcode solo corre en macOS, y Xcode 27 trae Swift 6.4 y pide macOS Tahoe 26.6. Con la cuenta gratuita pruebas en tu propio iPhone, con perfiles que vencen a los 7 días; para publicar, el Apple Developer Program cuesta 99 USD por año. De Swift alcanza con `let` antes que `var`, los opcionales que obligan a decidir qué pasa con `nil` (y `!` solo cuando un `nil` es un error de programación), structs `Decodable` para los datos que llegan en el sobre `{ data }`, clases para los modelos con identidad y protocolos como contratos. `async`/`await` con `URLSession` pide los datos sin congelar la pantalla, `try` obliga a atender el error, y el `ErrorDeApi` lleva el `traceId` hasta la pantalla. En SwiftUI, `body` es una función del estado: `@State` para lo que es de la vista, `@Binding` para escribir el estado de otra y `@Observable` para un modelo compartido que redibuja solo a quien leyó lo que cambió. `NavigationStack` navega por valor y `List` con `ForEach` muestra la colección, con sus cuatro estados. UIKit sigue vivo en las apps con historia, y las dos se mezclan con `UIHostingController`. El capítulo siguiente escribe la misma pantalla en Android, con Kotlin y Jetpack Compose.

## Pruébate

### Pruébate

- **¿Qué puedes hacer con una cuenta de Apple gratuita y qué necesita el Apple Developer Program?**
  Respuesta: Con la gratuita, instalar tu app en tu propio iPhone desde Xcode, con hasta 3 dispositivos y perfiles que vencen a los 7 días. Para publicar en la App Store, usar TestFlight o las notificaciones push hace falta el programa, que cuesta 99 USD por año.
- **`let precio: Int? = nil`. ¿Qué imprime `print(precio ?? 0)` y qué pasa con `print(precio!)`?**
  Respuesta: El primero imprime 0, el valor por omisión. El segundo detiene el programa con «Unexpectedly found nil while unwrapping an Optional value».
- **¿Por qué los datos de la API son structs y el modelo del catálogo es una clase?**
  Respuesta: Los structs son tipos de valor: se copian y nadie los cambia por debajo de la pantalla. El modelo tiene identidad y lo comparten las vistas mientras la pantalla existe, así que tiene que ser una referencia, una clase.
- **`URLSession` recibe un `404`. ¿Lanza un error por sí sola?**
  Respuesta: No. Como `fetch`, solo lanza un error cuando no hay respuesta. El cliente revisa el código de estado y lanza su propio `ErrorDeApi` con el codigo, el mensaje y el traceId del cuerpo.
- **¿Qué gana `.task` frente a crear un `Task` dentro de `onAppear`?**
  Respuesta: `.task` cancela la tarea sola cuando la vista desaparece, así que una respuesta tardía no escribe en una pantalla que ya no existe.
- **Renata agrega un producto al carrito y la lista de productos no lee el carrito. ¿Se recalcula el `body` de la lista con `@Observable`? ¿Y con `ObservableObject`?**
  Respuesta: Con `@Observable`, no: solo se redibujan las vistas que leyeron la propiedad que cambió. Con `ObservableObject`, sí: el cambio de un `@Published` avisa a todas las vistas que observan el objeto.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los tipos `Sendable` y por qué el compilador de Swift 6 se queja cuando una clase cruza de una tarea a otra?
   Pista: busca «Swift 6 Sendable data race safety migration guide».
2. ¿Qué hace exactamente una macro de Swift como `@Observable` y cómo se ve el código que genera?
   Pista: en Xcode, clic derecho sobre la macro y «Expand Macro»; busca también «Swift macros SE-0389».
3. ¿Qué diferencia hay entre `Task { }` y `Task.detached { }`, y por qué la segunda casi nunca hace falta?
   Pista: busca «Swift unstructured task detached actor inheritance».
4. ¿Cómo se pasa una fecha ISO 8601 como `"2026-10-14T19:32:05-05:00"` a un `Date` con `JSONDecoder`?
   Pista: busca «JSONDecoder dateDecodingStrategy iso8601».
5. ¿Qué es la conformidad automática de `Codable` y cómo se renombra una propiedad cuando el JSON usa otro nombre?
   Pista: busca «CodingKeys Swift».

## Para saber más

### Para saber más

- [The Swift Programming Language: The Basics](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/thebasics/) · constantes, variables y opcionales en el libro oficial de Swift, en inglés
- [The Swift Programming Language: Concurrency](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/concurrency/) · async/await, async let, tareas y actores, en inglés
- [Migrating from the Observable Object protocol to the Observable macro](https://developer.apple.com/documentation/swiftui/migrating-from-the-observable-object-protocol-to-the-observable-macro) · la guía de Apple para pasar de ObservableObject a @Observable, en inglés
- [SwiftUI Tutorials](https://developer.apple.com/tutorials/swiftui) · los tutoriales oficiales de Apple, paso a paso en Xcode, en inglés
- [Xcode: requisitos y versiones](https://developer.apple.com/support/xcode/) · la tabla de cada Xcode con su macOS, su Swift y sus SDK, en inglés
- [Choosing a Membership](https://developer.apple.com/support/compare-memberships/) · qué permite la cuenta gratuita y qué el Apple Developer Program, en inglés

---

# Android nativo: Kotlin y Jetpack Compose

*Esteban Arango ya tiene la pantalla de la tienda en iOS; ahora la quiere en Android, con las mismas dos vistas: la lista de productos y el pedido 59521 de Renata Ortiz. Este capítulo recorre lo justo para escribirla: Android Studio, el emulador y la fragmentación; el Kotlin que hace falta para leerla, con su seguridad frente a null en el tipo; las corrutinas y Flow, que esperan a la red sin congelar la pantalla; y Jetpack Compose, donde la interfaz es una función del estado y solo se vuelve a dibujar lo que cambió. El código se compila y se corre de verdad, y la pantalla consume la API de pedidos con su sobre data y su traceId.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aplicaciones-moviles/03-android.html.

## Android Studio, el emulador y la fragmentación de versiones y dispositivos

Esteban Arango, el desarrollador móvil de Tienda Ejemplo, terminó en el [capítulo 2](https://aaramirez.github.io/aplicaciones-moviles/02-ios.html) la pantalla de la tienda para iOS. La segunda mitad de los clientes usa Android, y la pantalla tiene que ser la misma: la lista de productos que manda la API de Diego Paz y el detalle del pedido 59521 de Renata Ortiz, entregado, con su reloj de pared, sus dos parlantes y su total de 173,70 USD. Lo que cambia es el taller.

> **Imagínalo así.** Abrir una panadería en otro país: la receta es la misma, pero el horno, las medidas y los inspectores son otros. En iOS hay un solo fabricante de hornos y pocos modelos. En Android hay cientos de fabricantes, cada uno con su versión del horno, y tu pan tiene que salir bien en todos, desde el último modelo hasta uno de hace ocho años.

El taller de Android es **Android Studio**, el **entorno de desarrollo integrado** (*integrated development environment*, IDE) oficial de Google, construido sobre IntelliJ IDEA de JetBrains, la misma empresa que creó Kotlin. Es gratuito, corre en Windows, macOS y Linux, y en diciembre de 2026 su versión estable es **Android Studio Rabbit 2** (2026.2.2). Trae el **SDK de Android** (*Software Development Kit*, el conjunto de bibliotecas y herramientas de cada versión del sistema), el editor con vista previa de las pantallas y el **emulador** (*Android Emulator*), que corre un teléfono virtual en tu computadora. Cada teléfono virtual es un **AVD** (*Android Virtual Device*, dispositivo virtual de Android): eliges el tamaño de pantalla y la versión del sistema, y lo arrancas como si fuera real, con su modo avión, su rotación y su GPS simulado.

A diferencia de Xcode, Android Studio no te pide una cuenta para compilar ni para instalar la app en tu propio teléfono: basta activar las opciones de desarrollador y conectarlo por USB o por wifi. La cuenta llega al publicar: Google Play pide una **cuenta de desarrollador** con una cuota de registro única de 25 USD, según la Ayuda de Play Console. Firmar la app y el viaje a la tienda son del [capítulo 10](https://aaramirez.github.io/aplicaciones-moviles/10-pruebas-y-publicacion.html).

Por debajo, Android Studio usa **Gradle** (*Gradle build tool*), la herramienta que descarga las dependencias, compila y empaqueta. El recorrido de tu código hasta el teléfono tiene varias estaciones:

*Diagrama: **De los archivos de Kotlin al teléfono.** A la izquierda, lo que escribe Esteban: los archivos `.kt` (con las funciones de Compose), los recursos (textos, íconos) y el manifiesto con el identificador `com.ejemplo.tienda`. Gradle los toma y los pasa por cuatro estaciones: el compilador de Kotlin con el complemento de Compose produce archivos `.class`; D8 (o R8, que además reduce el código) los convierte en bytecode DEX; AAPT2 compila los recursos; y el empaquetador arma un APK para probar o un AAB para Google Play, firmado con una clave. A la derecha, dos destinos: el emulador o un teléfono conectado (con `adb`), y Google Play, que genera desde el AAB un APK a la medida de cada teléfono. Abajo, en el teléfono, ART ejecuta el DEX.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/03-android.html#03-diagrama-1))

Dos siglas de la figura vuelven en todo el curso. El **APK** (*Android Package*) es el archivo instalable, un zip con el código, los recursos y la firma. El **AAB** (*Android App Bundle*) es el formato que se sube a Google Play: la tienda lo parte y le entrega a cada teléfono solo lo que necesita (su idioma, su densidad de pantalla, su procesador). El código no es el de la JVM de una computadora sino bytecode **DEX** (*Dalvik Executable*), que ejecuta **ART** (*Android Runtime*), el entorno de ejecución de Android, que lo compila a código de máquina en el teléfono.

### La fragmentación

Ahora el país de los cien hornos. La **fragmentación** (*fragmentation*) es la variedad de versiones de Android, fabricantes, tamaños de pantalla y potencias que conviven en la calle. Cada versión del sistema tiene un número entero, el **nivel de API** (*API level*): Android 7.0 es el 24 y Android 16 es el 36. Una app declara tres en su configuración:

- **`minSdk`**, la versión más vieja donde se instala. Las bibliotecas de Jetpack (AndroidX) usan hoy un `minSdk` por omisión de 24, que según developer.android.com cubre al 99 % de los usuarios por los registros de Google Play, la misma cifra que muestra el asistente de proyecto nuevo de Android Studio. Es un punto de partida razonable para la app de la tienda.
- **`targetSdk`**, la versión para la que la probaste: el sistema activa los comportamientos nuevos solo si la app dice conocerlos. Google Play exige que las apps nuevas y las actualizaciones apunten a Android 16 (API 36) o más nuevo desde el 31 de agosto de 2026.
- **`compileSdk`**, el SDK contra el que se compila, normalmente el más nuevo.

Cuántos teléfonos hay de cada versión cambia cada mes. La página de distribución de developer.android.com (con datos al 24 de noviembre de 2025) remite para el detalle a «Alcance y dispositivos» (*Reach and devices*) de Play Console, que muestra la distribución real de las instalaciones de tu app. Este capítulo no copia porcentajes: se miran ahí, con su fecha, el día que se decide.

La fragmentación también es de pantallas: teléfonos chicos, plegables, tabletas, letra agrandada. Por eso la interfaz no se dibuja en píxeles fijos sino en **dp** (*density-independent pixels*, píxeles independientes de la densidad), y por eso conviene probar en dos o tres AVD distintos. Y es de redes: el teléfono de Renata pasa del wifi de su casa a una red celular con más latencia, algo que se explica en [Cómo funciona un telco](https://aaramirez.github.io/telco/24-la-red-movil.html).

## Kotlin en lo justo: `val` y `var`, nulabilidad, clases de datos y funciones de extensión

**Kotlin** es el lenguaje de JetBrains presentado en 2011, con la versión 1.0 en febrero de 2016. Google lo anunció como lenguaje oficial de Android en 2017, y desde 2019 Android es *Kotlin-first*: Jetpack, Compose, la documentación y los proyectos nuevos de Android Studio están pensados para Kotlin. La versión más reciente es la 2.5.0, del 2 de diciembre de 2026, según kotlinlang.org. Kotlin corre sobre la JVM y se mezcla con Java en el mismo proyecto, y además compila a JavaScript, a WebAssembly y a código nativo, la base de Kotlin Multiplatform del [capítulo 4](https://aaramirez.github.io/aplicaciones-moviles/04-multiplataforma.html).

Si vienes de JavaScript, la mayor parte se lee sola. Esto es lo justo para la pantalla de la tienda.

**`val` y `var`.** `val` es como `const`: no se reasigna. `var` es como `let`. El tipo se infiere, y cuando se escribe va después del nombre: `val clienta: String = "Renata Ortiz"`. La regla de la casa es `val` siempre que se pueda.

**Clases de datos.** Una **clase de datos** (*data class*) guarda valores y nada más, y el compilador le escribe `equals`, `hashCode`, `toString` y `copy`. Dos objetos con los mismos valores son iguales (`==`), y `copy` crea uno nuevo cambiando solo un campo. Es la forma natural de representar lo que llega de la API:

```
data class Dinero(val monto: String, val moneda: String = "USD")
data class Linea(val nombre: String, val cantidad: Int, val precioUnitario: Dinero)
data class Pedido(
    val pedidoId: Int,
    val estado: String,
    val lineas: List<Linea>,
    val total: Dinero,
    val enviadoEn: String? = null,   // el ? dice: puede no haber fecha de envío
)
```

**Funciones de extensión.** Una **función de extensión** (*extension function*) agrega un método a un tipo que no es tuyo, sin heredar ni modificar la clase. Es azúcar sintáctica: por dentro es una función normal que recibe el objeto como primer parámetro.

```
fun Dinero.comoTexto(): String = "${monto.replace('.', ',')} $moneda"
// Dinero("173.70").comoTexto()  da  "173,70 USD"
```

### La nulabilidad: el `null` está en el tipo

Aquí está la idea que más distingue a Kotlin. En JavaScript, `pedido.total` compila siempre y, si `pedido` es `null`, revienta al correr con `TypeError: Cannot read properties of null`. En Java pasa lo mismo con la famosa `NullPointerException`. Kotlin mueve esa pregunta del momento de correr al momento de compilar: la **nulabilidad** (*null safety*) es parte del tipo. `Pedido` nunca es `null`. `Pedido?` puede serlo, y el compilador no te deja usarlo como si no lo fuera.

```
fun buscarPedido(id: Int): Pedido? = …   // 59521 existe; 99999 no

val pedido = buscarPedido(99999)
println(pedido.total)
// error: unsafe call on receiver of nullable type 'Pedido?'. Consider using
// a safe call '?.' or non-null asserted call '!!.'.
```

Ese mensaje es el que imprime de verdad `kotlinc` 2.5.0. Para usar un `Pedido?` hay que decidir qué pasa si es `null`, y Kotlin da cinco formas:

*Diagrama: **Cinco formas de abrir un `Pedido?`.** Arriba, `buscarPedido(id)` devuelve un `Pedido?`: una caja que puede traer el pedido 59521 o estar vacía (`null`). Abajo, cinco caminos, cada uno con lo que da si hay pedido y si no. La **llamada segura** `pedido?.total` da el total o `null`. El **operador Elvis** `pedido?.estado ?: "no existe"` da el estado o un valor por omisión. La **conversión inteligente** `if (pedido != null)` deja usar `pedido` como `Pedido` dentro del bloque. `pedido?.let { … }` corre el bloque solo si hay pedido. Y la **aserción** `pedido!!.total`, en naranja, da el total o lanza `NullPointerException`: es la única que puede fallar al correr, y se escribe a propósito. A la derecha, en gris, `pedido.total` sin nada: no compila.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/03-android.html#03-diagrama-2))

La **conversión inteligente** (*smart cast*) es la más elegante: después de comprobar `if (pedido != null)`, el compilador sabe que dentro del bloque no lo es, y no pide nada más. El **operador Elvis** (*Elvis operator*) `?:`, llamado así por el copete que dibuja de lado, es el que más se usa en pantallas: «si no hay dato, muestra esto». Y `!!` existe para cuando sabes algo que el compilador no sabe; si te equivocas, la app se cierra. En una pantalla, casi nunca es la respuesta.

> **Laboratorio interactivo: La nulabilidad de Kotlin: escribe una línea que pueda fallar con null y mira al compilador detenerla**
>
> Elige qué pedido busca la pantalla (el 59521, que existe, o el 99999, que no) y cómo escribes la línea que muestra su total en `Text`. Mira primero al compilador: si la línea no compila, el teléfono ni siquiera recibe la app. Si compila, mira lo que muestra el teléfono, o cómo se cierra con `!!`. Abajo, la misma línea en JavaScript, que compila siempre y falla al correr. Los mensajes del compilador son los que imprime `kotlinc` 2.5.0; el teléfono y la compilación están simulados en JavaScript.
>
> El compilador y el teléfono están **simulados en JavaScript**. Los mensajes de error son los que imprime de verdad `kotlinc` 2.5.0 con este mismo código, y los datos son los del pedido 59521 de la API del proyecto.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-moviles/03-android.html#03-lab-1

### Práctica (en la terminal): Compila Kotlin en tu computadora y lee la API de pedidos

Vas a compilar con `kotlinc` dos archivos de Kotlin puro del proyecto: `Basicos.kt`, con todo lo de esta sección, y `LeerApi.kt`, que pide los productos y el pedido 59521 a la API con el cliente HTTP de Java. Necesitas Node 22.18 o más nuevo y un JDK (si `java -version` no responde, instala uno, por ejemplo el de Eclipse Temurin). Primero, en una terminal, descarga el proyecto y levanta la API:

```
# Windows (PowerShell)
curl.exe -L -o tienda-movil.zip https://aaramirez.github.io/aplicaciones-moviles/tienda-movil.zip
tar -xf tienda-movil.zip
cd tienda-movil
npm run api

# macOS y Linux
curl -L -o tienda-movil.zip https://aaramirez.github.io/aplicaciones-moviles/tienda-movil.zip
unzip tienda-movil.zip
cd tienda-movil
npm run api
```

Deja esa terminal abierta. En otra, desde `tienda-movil`, instala el compilador de Kotlin (en Windows, se descomprime dentro de la carpeta y vale solo para esa terminal), compila y corre:

```
# Windows (PowerShell)
curl.exe -L -o kotlin-compiler.zip https://github.com/JetBrains/kotlin/releases/download/v2.5.0/kotlin-compiler-2.5.0.zip
tar -xf kotlin-compiler.zip
$env:Path = "$PWD\kotlinc\bin;" + $env:Path
kotlinc cap03_android/kotlin/Basicos.kt -include-runtime -d basicos.jar
[Console]::OutputEncoding = [Text.Encoding]::UTF8
java "-Dstdout.encoding=UTF-8" -jar basicos.jar
kotlinc cap03_android/kotlin/LeerApi.kt -include-runtime -d leerapi.jar
java "-Dstdout.encoding=UTF-8" -jar leerapi.jar

# macOS
brew install kotlin
kotlinc cap03_android/kotlin/Basicos.kt -include-runtime -d basicos.jar
java -jar basicos.jar
kotlinc cap03_android/kotlin/LeerApi.kt -include-runtime -d leerapi.jar
java -jar leerapi.jar

# Linux
sudo snap install --classic kotlin
kotlinc cap03_android/kotlin/Basicos.kt -include-runtime -d basicos.jar
java -jar basicos.jar
kotlinc cap03_android/kotlin/LeerApi.kt -include-runtime -d leerapi.jar
java -jar leerapi.jar
```

1. Lee la salida de `basicos.jar` al lado de `Basicos.kt`: cada línea sale de una de las ideas de la sección.
2. Abre `Basicos.kt`, quita las barras `//` de la línea `// println(otro.total)` y vuelve a compilar.
3. Compara los `X-Trace-Id` que imprime `leerapi.jar` con los que anota la terminal de la API. Al terminar, detén la API con Ctrl+C.

**Qué observar:** cada compilación tarda unos segundos y no imprime nada si todo está bien. `basicos.jar` imprime, entre otras, `Total del 59521: 173,70 USD`, `Total del 99999: null`, `Estado del 99999: no existe` (el Elvis), `Linea(nombre=Parlante modelo D, cantidad=2, precioUnitario=Dinero(monto=79.90, moneda=USD))` (el `toString` de la clase de datos), `¿Iguales? true` y al final `otro!! lanzó NullPointerException`. Al quitar el comentario, `kotlinc` se niega a compilar con `unsafe call on receiver of nullable type 'Pedido?'` y no genera el jar. `leerapi.jar` imprime `GET /api/v1/productos → 200`, que el sobre empieza con `{"data":[` y que trae 10 productos, el pedido 59521 `entregado` con total `173.70 USD`, y para el 99999 `ErrorDeApi 404 pedido-no-encontrado: «No existe el pedido 99999.»` con un `traceId` de 16 caracteres: el mismo que anotó la terminal de la API para esa petición. Sin instalar nada, puedes pegar `Basicos.kt` entero en [Kotlin Playground](https://play.kotlinlang.org) y tocar «Run».

## Corrutinas y `Flow`

La pantalla de la tienda tiene que pedir dos cosas a la red, la lista de productos y el pedido 59521, y mientras tanto no puede congelarse. En Android, todo lo que se dibuja pasa por un solo hilo, el **hilo principal** (*main thread*). Si ese hilo se queda esperando la red, la pantalla no responde, y si pasan unos segundos el sistema muestra el aviso de «la app no responde» (*Application Not Responding*, ANR). En JavaScript resolviste esto con promesas y `async`/`await` (las explica el curso de [JavaScript](https://aaramirez.github.io/javascript/temario.html)). En Kotlin, con corrutinas.

> **Imagínalo así.** Un mesero con muchas mesas. No se queda parado junto a la cocina esperando un plato: toma el pedido, lo deja en la ventanilla y atiende otra mesa. Cuando el plato está listo, vuelve a esa mesa y sigue donde estaba. Una corrutina es ese pedido en curso; el mesero es el hilo, que nunca se queda quieto.

Una **corrutina** (*coroutine*) es un trabajo que puede pausarse sin bloquear el hilo y retomarse después. Una **función de suspensión** (*suspending function*), marcada con `suspend`, es una función que puede pausar: `delay(300)`, una petición HTTP o una lectura de la base. Se parece a una función `async` de JavaScript, con una diferencia que se agradece: no hace falta escribir `await` en cada llamada; la suspensión se ve en el tipo.

Las corrutinas siempre viven dentro de un **alcance** (*CoroutineScope*). Es la regla de la **concurrencia estructurada** (*structured concurrency*): si el alcance se cancela, se cancelan todas sus corrutinas hijas, y un error en una hija sube al padre. En la app, el alcance es `viewModelScope`, que se cancela solo cuando la pantalla se va para siempre: ninguna petición queda huérfana escribiendo en una pantalla que ya no existe. Y cada corrutina corre en un **despachador** (*dispatcher*) que elige el hilo: `Dispatchers.Main` para tocar la interfaz, `Dispatchers.IO` para esperar la red o el disco.

```
fun cargar(pedidoId: Int): Job = alcance.launch {      // empieza una corrutina
    _estado.value = EstadoPantalla.Cargando
    _estado.value = try {
        coroutineScope {
            val productos = async { ApiSimulada.productos() }    // las dos a la vez
            val pedido = async { ApiSimulada.pedido(pedidoId) }
            EstadoPantalla.Listo(productos.await(), pedido.await())
        }
    } catch (e: ErrorDeApi) {
        EstadoPantalla.Error(e.message, e.traceId)
    }
}
```

`launch` empieza una corrutina y no devuelve resultado; `async` empieza una que devuelve un valor futuro, que se espera con `await()`, como `Promise.all` cuando hay varias. Las dos peticiones salen juntas y la pantalla espera a la más lenta, no a la suma:

*Diagrama: **Dos peticiones en paralelo sin congelar la pantalla.** Cuatro participantes: el hilo principal, la corrutina del ViewModel, el hilo de entrada y salida y la API de pedidos. ① La pantalla aparece y el ViewModel lanza una corrutina en `viewModelScope`; el estado pasa a «cargando». ② La corrutina abre dos `async`: `GET /api/v1/productos` y `GET /api/v1/pedidos/59521`, en `Dispatchers.IO`. ③ La corrutina se suspende (franja punteada): el hilo principal queda libre y la persona puede desplazarse o tocar botones. ④ Llega la lista de productos a los 300 ms y luego el pedido a los 500 ms, cada uno en su sobre `{ data }`. ⑤ La corrutina se retoma en el hilo principal y publica «listo» en el `StateFlow`; la pantalla se vuelve a dibujar. A la derecha, la cuenta de la demostración: en serie, unos 800 ms; en paralelo, unos 500 ms.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/03-android.html#03-diagrama-3))

### `Flow`: valores que llegan en el tiempo

Una función `suspend` devuelve un valor. Para una secuencia de valores que llegan con el tiempo (los estados de un pedido, los cambios de una base local), Kotlin tiene **`Flow`** (flujo). Un `Flow` es **frío** (*cold*): no hace nada hasta que alguien lo recolecta con `collect`, y se encadena con operadores conocidos como `map` y `filter`. Si conoces los observables de RxJS, es la misma idea, hecha con corrutinas.

Para el estado de una pantalla se usa una variante, **`StateFlow`**: siempre tiene un valor actual, quien empieza a observarlo recibe ese valor de inmediato, y solo avisa cuando el valor cambia de verdad (si se asigna uno igual, no emite). Es exactamente lo que una pantalla necesita: «¿cómo está esto ahora?» y «avísame cuando cambie».

### Práctica (en el navegador): Corre las corrutinas en Kotlin Playground

Kotlin Playground (`play.kotlinlang.org`) compila y corre Kotlin en el navegador, sin cuenta, y ya trae la biblioteca de corrutinas. Vas a correr `Corrutinas.kt`, que simula la API con los mismos datos del proyecto: la lista de productos tarda 300 ms y el pedido 500 ms.

1. Abre [Kotlin Playground](https://play.kotlinlang.org), borra el ejemplo y pega el contenido de `cap03_android/kotlin/Corrutinas.kt` (está en el proyecto que descargaste en la práctica anterior). Toca «Run».
2. En `TiendaViewModel.cargar`, cambia las dos líneas con `async { … }` y sus `await()` por llamadas directas, una después de otra. Vuelve a correr.
3. En `main`, cambia `vm.cargar(99999)` por `vm.cargar(59530)` y corre otra vez.

**Qué observar:** la primera corrida imprime `1) En serie: unos 800 ms · en paralelo: unos 500 ms`; el flow imprime `creado`, `enviado` y `entregado` (el `filter` quitó `pagado`) solo después de la línea que dice que nadie lo recolectaba; la pantalla pasa por `cargando…`, `3 productos y el pedido 59521 (173,70 USD)`, `cargando…` y `error «No existe el pedido 99999.» · traceId 9daa37e51b591d75`; y el sondeo se consulta tres veces antes de cancelarse. Sin `async`, el ViewModel tarda la suma de las dos esperas. Con el 59530 también sale un error: la API simulada de este archivo solo conoce el pedido de Renata. La salida es la misma en el Playground y en la terminal de esta máquina, con Kotlin 2.5.0 y `kotlinx-coroutines` 1.11.0.

## Jetpack Compose: funciones composables y recomposición

**Jetpack Compose** es el conjunto de herramientas de interfaz de Android, estable desde la versión 1.0 del 28 de julio de 2021. Es declarativo, como SwiftUI y como React: no le dices a la pantalla «cambia este texto», le describes cómo se ve para un estado dado, y Compose se encarga del resto. La idea y su historia, desde React, están en [Aplicaciones web](https://aaramirez.github.io/aplicaciones-web/12-react.html).

> **Imagínalo así.** Un tablero de aeropuerto. Nadie sube con una escalera a cambiar una letra cuando un vuelo se atrasa: el sistema recibe el estado nuevo de cada vuelo y las paletas que deben cambiar giran solas. Las demás se quedan quietas. Compose es el tablero: tú cambias el estado; él decide qué paletas giran.

Una **función composable** (*composable function*) es una función de Kotlin marcada con `@Composable` que describe un pedazo de interfaz. No devuelve nada: emite elementos al llamar a otras composables, como `Text`, `Button`, `Row` o `Column`. Se escriben con mayúscula inicial, como los componentes de React:

```
@Composable
fun TarjetaProducto(producto: Producto, enCarrito: Int, alAgregar: () -> Unit) {
    Card(Modifier.fillMaxWidth()) {
        Row(Modifier.padding(12.dp), verticalAlignment = Alignment.CenterVertically) {
            Column(Modifier.weight(1f)) {
                Text(producto.nombre, style = MaterialTheme.typography.titleMedium)
                Text("${producto.categoria} · ${producto.precio.comoTexto()}")
                if (enCarrito > 0) Text("En el carrito: $enCarrito")
            }
            Button(onClick = alAgregar) { Text("Agregar") }
        }
    }
}
```

Tres detalles para quien viene de React. El `if` va directo en el código: no hay JSX ni operadores ternarios dentro de llaves. Los **modificadores** (*modifiers*), `Modifier.fillMaxWidth().padding(12.dp)`, hacen el trabajo del CSS: tamaño, margen, fondo, clic; se encadenan y el orden importa. Y la tarjeta no sabe nada de la API ni del carrito: recibe valores y una lambda para avisar el clic.

La primera vez que corre, Compose ejecuta las funciones y arma un árbol, la **composición** (*composition*). Cuando un estado cambia, vuelve a ejecutar solo las funciones que leen ese estado: es la **recomposición** (*recomposition*). Antes de volver a llamar a una función hija, compara sus parámetros con los de la vez anterior; si son iguales, la salta.

*Diagrama: **El árbol de composición y lo que se recompone al agregar al carrito.** Arriba, `AppTienda` y debajo `PantallaProductos`, que lee el estado del ViewModel. De ella cuelgan `Encabezado(unidades)`, `OutlinedTextField(texto)` y `LazyColumn`, con una `TarjetaProducto` por cada producto visible (en la figura, cuatro). Renata toca «Agregar» en la «Cafetera modelo A»: el carrito pasa de 0 a 1. En naranja, lo que se vuelve a ejecutar: `AppTienda` y `PantallaProductos` (leen el estado), `Encabezado` (su parámetro `unidades` pasó de 0 a 1), `LazyColumn` y la tarjeta de la cafetera (`enCarrito` pasó de 0 a 1). En gris, lo que Compose salta porque sus parámetros no cambiaron: el buscador y las demás tarjetas. Abajo, la regla: se recompone quien lee el estado que cambió, y se salta quien recibe lo mismo.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/03-android.html#03-diagrama-4))

¿Cómo sabe Compose que un parámetro es «igual»? Por su **estabilidad** (*stability*). Una clase de datos con solo `val` de tipos estables, como `Producto`, es estable, y se compara con `equals`: dos productos con los mismos valores son iguales aunque sean objetos distintos. Desde Kotlin 2.0.20 está activa por omisión la **omisión fuerte** (*strong skipping*): incluso los parámetros inestables, como una `List` que llega de otro módulo, permiten saltar, pero se comparan por identidad (`===`). Eso tiene una consecuencia práctica: si en cada recomposición creas una lista nueva con `filter`, la hija siempre ve un objeto distinto y nunca se salta. Por eso la pantalla guarda el filtro con `remember(productos, texto) { … }`, que solo lo recalcula cuando cambia una de sus claves.

Dos reglas más, de la documentación oficial («Thinking in Compose»): una composable puede ejecutarse muchas veces, en cualquier orden, y una recomposición puede cancelarse a la mitad. Así que una composable no debe tener **efectos secundarios** (*side effects*): no hace peticiones, no escribe en una variable global, no cuenta clics en una variable propia. Lo que deba pasar una sola vez va en un efecto con su clave, como `LaunchedEffect(pedidoId) { … }`, que se verá en la navegación.

> **Laboratorio interactivo: Recomposición: cambia un estado y mira qué composables se vuelven a dibujar**
>
> El teléfono muestra la lista de productos de la tienda. Agrega un producto al carrito, escribe en el buscador, desplaza la lista u ordénala por precio, y mira en el árbol qué funciones se vuelven a ejecutar (naranja), cuáles se saltan (gris) y cuáles se componen por primera vez (verde), con su contador. Cambia dos decisiones del código: si el filtro se guarda con `remember` y si las filas del `LazyColumn` llevan `key`. Es un modelo simplificado de las reglas de Compose, escrito en JavaScript para este curso; no es Compose.
>
> Un **modelo simplificado de las reglas de Compose**, escrito en JavaScript para este curso (no es Compose): se recompone quien lee el estado que cambió; una función hija se salta si recibe los mismos parámetros; `LazyColumn` compone solo las filas que se ven (aquí, cinco). Los productos y los precios son los de la API del proyecto. Los contadores imitan las columnas del Inspector de diseño de Android Studio.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-moviles/03-android.html#03-lab-2

## Estado en Compose y `ViewModel`

Hay dos clases de estado en la pantalla, y conviene no mezclarlas. El estado **de la interfaz**, como el texto del buscador, vive en la propia composable. El estado **de la pantalla**, lo que viene de la red y sobrevive a todo lo demás, vive en un `ViewModel`.

Para el primero, Compose tiene `mutableStateOf`: un valor observable que, al cambiar, provoca la recomposición de quien lo lee. Como la función se vuelve a ejecutar, el valor tiene que guardarse fuera de ella: eso hace `remember`. Y `rememberSaveable` lo guarda además en el estado que el sistema conserva cuando gira la pantalla o cierra la app en segundo plano (ese ciclo de vida es del [capítulo 6](https://aaramirez.github.io/aplicaciones-moviles/06-ciclo-de-vida.html)):

```
var texto by rememberSaveable { mutableStateOf("") }
OutlinedTextField(value = texto, onValueChange = { texto = it }, label = { Text("Buscar productos") })
```

Es el mismo `useState` de React con otra sintaxis. Y como en React, la regla es **elevar el estado** (*state hoisting*): una composable reutilizable no guarda su estado, lo recibe como parámetro y avisa los cambios con una lambda. `TarjetaProducto` no sabe cuántos productos hay en el carrito: lo recibe en `enCarrito` y avisa con `alAgregar`.

Para el segundo, Android tiene el **`ViewModel`**, de la biblioteca Lifecycle de Jetpack: el **contenedor del estado** (*state holder*) de una pantalla. Su virtud principal, según la documentación, es que sobrevive a los cambios de configuración: al girar el teléfono, Android destruye y recrea la actividad, pero el `ViewModel` sigue vivo, con su estado y sus peticiones en curso. No vuelve a pedir los productos. La forma recomendada de exponer su estado es un `StateFlow` de solo lectura:

```
class TiendaViewModel(private val api: ApiTienda = ApiTienda()) : ViewModel() {
    private val _estado = MutableStateFlow(EstadoTienda())
    val estado: StateFlow<EstadoTienda> = _estado.asStateFlow()   // la pantalla solo lee

    init { cargarProductos() }

    fun cargarProductos() {
        _estado.update { it.copy(productos = Carga.Cargando) }
        viewModelScope.launch {
            val resultado = intentar { api.productos() }
            _estado.update { it.copy(productos = resultado) }
        }
    }

    fun agregarAlCarrito(productoId: Int) {
        _estado.update { actual ->
            val cantidad = actual.carrito[productoId] ?: 0
            actual.copy(carrito = actual.carrito + (productoId to cantidad + 1))
        }
    }
    // abrirPedido(pedidoId) es igual a cargarProductos, con api.pedido(pedidoId)
}
```

`EstadoTienda` es una clase de datos inmutable con todo lo que la pantalla necesita, y `Carga` es una **interfaz sellada** (*sealed interface*), un tipo con un número cerrado de formas: `Cargando`, `Listo(valor)` o `Fallo(mensaje, traceId)`. Un `when` sobre una interfaz sellada obliga a cubrir los tres casos, así que nadie puede olvidarse de dibujar el error. Es la misma idea de los cuatro estados de una petición de [Frontend](https://aaramirez.github.io/frontend/05-consumir-apis.html), escrita en el tipo.

El cliente de la API vive aparte, en `ApiTienda.kt`, y hace en Kotlin lo que `comun/api.js` hace en JavaScript: abre el sobre `{ data }` de los lineamientos de referencia ([Backend y APIs, capítulo 14](https://aaramirez.github.io/backend/14-lineamientos.html)) y convierte el error `{"error": {"codigo", "mensaje"}, "traceId"}` en un `ErrorDeApi`. El `ViewModel` lo traduce a `Carga.Fallo`, y la pantalla muestra el mensaje y, debajo, «Si llamas a soporte, dicta este código» con el `traceId`.

*Diagrama: **El flujo unidireccional: los eventos suben, el estado baja.** Cinco participantes: la persona, la pantalla de Compose, el `TiendaViewModel`, `ApiTienda` y la API de pedidos. ① Renata abre su pedido; la pantalla llama a `vm.abrirPedido(59521)`. ② El ViewModel pone `pedido = Cargando` en su `StateFlow` y lanza una corrutina. ③ `ApiTienda` pide `GET /api/v1/pedidos/59521` en `Dispatchers.IO`. ④ La API responde `200` con `{ "data": { "pedidoId": 59521, … } }`; `ApiTienda` abre el sobre y devuelve un `Pedido`. ⑤ El ViewModel publica `Listo(pedido)`; `collectAsStateWithLifecycle` entrega el estado nuevo y la pantalla se recompone con las dos líneas y el total de 173,70 USD. Abajo, en naranja, la otra rama: con el 99999 la API responde `404` con `pedido-no-encontrado` y un `traceId`; el ViewModel publica `Fallo` y la pantalla muestra el mensaje, el código para soporte y «Reintentar».* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/03-android.html#03-diagrama-5))

En la pantalla, el estado se lee con `collectAsStateWithLifecycle()`, que convierte el `StateFlow` en estado de Compose y deja de recolectar cuando la app pasa al fondo, para no gastar batería:

```
@Composable
fun AppTienda(vm: TiendaViewModel = viewModel()) {
    val estado by vm.estado.collectAsStateWithLifecycle()
    // … PantallaProductos(estado = estado, alAgregar = vm::agregarAlCarrito, …)
}
```

Este reparto, la pantalla que solo dibuja el estado y avisa eventos y el `ViewModel` que guarda el estado y hace el trabajo, es el **flujo unidireccional de datos** (*unidirectional data flow*, UDF), y es la base de MVVM. Los patrones de arquitectura móvil (MVVM, MVI, el repositorio entre el `ViewModel` y la red) son del [capítulo 8](https://aaramirez.github.io/aplicaciones-moviles/08-patrones-moviles.html); la base local y el modo sin conexión, del [capítulo 7](https://aaramirez.github.io/aplicaciones-moviles/07-datos-sin-conexion.html).

## Navegación y listas perezosas

La app tiene dos pantallas: la lista de productos y el detalle del pedido. Pasar de una a otra y volver con el gesto de atrás es la **navegación**, y Android la piensa como una **pila de navegación** (*back stack*): ir adelante es poner una pantalla encima; volver es quitarla.

**Navigation 3**, la biblioteca de navegación de Jetpack pensada para Compose (versión estable 1.2.2 en diciembre de 2026), toma esa idea al pie de la letra: la pila es una lista que la app controla. Cada pantalla se identifica con una **clave** (*key*), normalmente un objeto o una clase de datos con sus argumentos, y `NavDisplay` dibuja la que está arriba:

```
data object Productos
data class DetallePedido(val pedidoId: Int)

val pila = remember { mutableStateListOf<Any>(Productos) }
NavDisplay(
    backStack = pila,
    onBack = { pila.removeLastOrNull() },
    entryProvider = { clave ->
        when (clave) {
            is Productos -> NavEntry(clave) {
                PantallaProductos(estado, alAbrirPedido = { id -> pila.add(DetallePedido(id)) }, …)
            }
            is DetallePedido -> NavEntry(clave) {
                LaunchedEffect(clave.pedidoId) { vm.abrirPedido(clave.pedidoId) }
                PantallaPedido(estado.pedido, alVolver = { pila.removeLastOrNull() }, …)
            }
            else -> NavEntry(Unit) { Text("Pantalla desconocida") }
        }
    },
)
```

`LaunchedEffect(clave.pedidoId)` es el efecto del que hablaba la sección anterior: corre la petición al entrar a la pantalla y solo vuelve a correrla si cambia el pedido, no en cada recomposición. Muchos proyectos existentes usan la biblioteca anterior, Navigation Compose, con un `NavHost` y rutas; la idea de la pila es la misma. El enlace profundo que abre el pedido 59521 desde la notificación «Tu pedido 59521 salió» es del [capítulo 6](https://aaramirez.github.io/aplicaciones-moviles/06-ciclo-de-vida.html).

### Listas perezosas

La tienda tiene diez productos en la muestra, pero una tienda real tiene miles. Dibujar mil tarjetas para mostrar seis es gastar memoria y batería. Una **lista perezosa** (*lazy list*) compone solo las filas que se ven, y al desplazarse compone las que entran y descarta las que salen. En Compose es `LazyColumn` (o `LazyRow` y `LazyVerticalGrid`):

```
LazyColumn(verticalArrangement = Arrangement.spacedBy(8.dp)) {
    items(visibles, key = { it.productoId }) { producto ->
        TarjetaProducto(producto, enCarrito = estado.carrito[producto.productoId] ?: 0,
            alAgregar = { alAgregar(producto.productoId) })
    }
}
```

La **clave** de cada fila (`key = { it.productoId }`) le dice a Compose qué fila es cuál. Sin ella, la identidad es la posición: si la lista se reordena por precio, la fila 1 ahora muestra otro producto, Compose recompone todas las que cambiaron de lugar y el estado guardado con `remember` dentro de una fila queda pegado a la posición, no al producto. Con la clave, las filas se mueven con su producto y solo se recompone lo que cambió de verdad. Es el `key` de las listas de React, y lo pruebas en el laboratorio de la recomposición.

*Diagrama: **La pila de navegación y la lista perezosa.** A la izquierda, tres momentos de la pila de Navigation 3: al abrir la app, `[Productos]`; al tocar «Ver mi pedido 59521», `[Productos, DetallePedido(59521)]`, y `NavDisplay` dibuja la de arriba; al volver, `removeLastOrNull()` deja otra vez `[Productos]`. A la derecha, la lista de diez productos de la tienda y la ventana del teléfono: solo las seis filas que se ven están compuestas (verdes); las demás no existen todavía (punteadas). Al desplazar, entran dos filas nuevas y salen dos por arriba. Cada fila lleva delante su clave, el `productoId`, que la sigue cuando la lista se reordena.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/03-android.html#03-diagrama-6))

## Las vistas XML: lo que todavía vas a encontrar en proyectos existentes

Antes de Compose, y en buena parte de las apps que siguen en la calle, la interfaz de Android se escribía en dos lugares. El diseño iba en archivos XML de **diseño** (*layouts*), con elementos como `LinearLayout`, `TextView` y `Button`. El código, en Kotlin o en Java, buscaba cada elemento por su identificador y lo cambiaba a mano:

```
<LinearLayout android:orientation="horizontal" android:padding="12dp" …>
    <TextView android:id="@+id/nombre" … />
    <TextView android:id="@+id/precio" … />
    <Button android:id="@+id/agregar" android:text="Agregar" … />
</LinearLayout>
```

```
override fun onBindViewHolder(fila: Fila, posicion: Int) {
    val producto = getItem(posicion)
    fila.nombre.text = producto.nombre
    fila.precio.text = "${producto.categoria} · ${producto.precio.comoTexto()}"
    fila.agregar.setOnClickListener { alAgregar(producto.productoId) }
}
```

Es el estilo **imperativo**: el código dice qué cambiar, paso a paso, y es fácil olvidarse de actualizar una vista cuando cambia el dato. Cada **vista** (*View*) es un objeto vivo con su propio estado, que el sistema crea al **inflar** (*inflate*) el XML. La lista equivalente al `LazyColumn` es **`RecyclerView`**: recicla las filas que salen de la pantalla y obliga a volver a llenarlas en `onBindViewHolder`, y su `DiffUtil` compara la lista vieja con la nueva para animar solo lo que cambió, el mismo trabajo que hacen las claves en Compose. La carpeta `legado/` del proyecto trae la tarjeta y el adaptador completos, para compararlos con `Pantallas.kt`.

Lo vas a encontrar en tres formas: proyectos enteros con vistas XML, a veces con **View Binding** (que genera una clase con las vistas de cada XML y evita `findViewById`); pantallas en Compose dentro de una app XML, con `ComposeView`; y vistas XML viejas dentro de Compose, con `AndroidView`. La migración se hace por pantallas, no de una vez.

> **En la práctica.** Las apps grandes no se reescriben en Compose de un día para otro. La documentación de Android recomienda empezar por las pantallas nuevas y por componentes chicos y reutilizables, metidos en las pantallas XML existentes con `ComposeView`, e ir subiendo. En el día a día, dos herramientas de Android Studio acompañan al código de este capítulo: la vista previa (`@Preview`), que dibuja una composable en el editor sin abrir el emulador, y el Inspector de diseño (*Layout Inspector*), que muestra el árbol de composición de la app en marcha y cuántas veces se recompuso y se saltó cada función, la versión de verdad del laboratorio de este capítulo. Y del lado de las dependencias, la **lista de materiales** de Compose (*Bill of Materials*, BOM) fija versiones que funcionan juntas: en diciembre de 2026 es `androidx.compose:compose-bom:2026.11.01`, y con ella cada biblioteca de Compose se declara sin número de versión.

## Lo que te llevas

**Seguridad frente a `null` en el tipo y recomposición selectiva.** En Kotlin, `Pedido` y `Pedido?` son tipos distintos: el compilador detiene la línea que podría fallar con `null` y te obliga a decidir qué pasa con la llamada segura, el Elvis, la conversión inteligente o `let`, y deja `!!` para cuando lo escribes a propósito. Las clases de datos con `val` representan lo que llega de la API, se comparan por valor y se cambian con `copy`. Las corrutinas esperan a la red sin bloquear el hilo principal, viven en un alcance que las cancela juntas y corren en paralelo con `async`; `Flow` trae valores en el tiempo y `StateFlow` guarda el estado actual. En Compose, la interfaz es una función del estado: al cambiar un estado se vuelven a ejecutar solo las composables que lo leen, y se saltan las que reciben los mismos parámetros, siempre que sean estables, no se creen de nuevo en cada pasada y las filas de las listas lleven su clave. El `ViewModel` guarda el estado de la pantalla en un `StateFlow`, sobrevive al giro y traduce el sobre `data` y el error con `traceId` a estados que la pantalla sabe dibujar. El capítulo siguiente construye la misma pantalla una sola vez para las dos plataformas.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre `minSdk` y `targetSdk`?**
  Respuesta: `minSdk` es la versión más vieja de Android donde la app se instala. `targetSdk` es la versión para la que se probó: el sistema activa los comportamientos nuevos solo si la app dice conocerlos, y Google Play exige un mínimo.
- **¿Por qué no compila `pedido.total` si `pedido` es de tipo `Pedido?`, y cuál de las formas de abrirlo puede fallar al correr?**
  Respuesta: Porque `Pedido?` puede ser `null` y el compilador exige decidir qué pasa en ese caso. `!!` es la única que puede fallar al correr, con `NullPointerException`.
- **`Text` espera un `String`. ¿Por qué `Text(pedido?.total?.comoTexto())` no compila y cómo se arregla sin `!!`?**
  Respuesta: La llamada segura da un `String?`, que no es un `String`. Se arregla con el Elvis: `?: "Pedido no encontrado"`, o con `if (pedido != null)`.
- **La lista de productos tarda 300 ms y el pedido 500 ms. ¿Cuánto espera la pantalla con dos `async` y cuánto con dos llamadas seguidas?**
  Respuesta: Unos 500 ms con `async`, porque las dos peticiones salen juntas, y unos 800 ms seguidas, porque se suman.
- **Al agregar la «Cafetera modelo A» al carrito, ¿por qué no se recompone la tarjeta de la «Olla modelo E»?**
  Respuesta: Porque sus parámetros (`producto` y `enCarrito`) son iguales a los de la vez anterior y son estables, así que Compose salta esa función.
- **¿Qué gana la app al guardar el estado en un `ViewModel` en lugar de en la actividad?**
  Respuesta: El `ViewModel` sobrevive a los cambios de configuración, como girar la pantalla: el estado y las peticiones en curso siguen, y no hay que volver a pedir los datos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué hace R8 además de convertir a DEX, y por qué hay que darle reglas para que no borre clases que se usan por reflexión?
   Pista: busca «R8 shrinking keep rules Android».
2. ¿Qué fue Project Treble y por qué cambió la velocidad con que los fabricantes actualizan Android?
   Pista: busca «Project Treble vendor interface Android 8.0».
3. ¿En qué se diferencia un `SharedFlow` de un `StateFlow`, y cuándo conviene usarlo para eventos de una sola vez, como un aviso?
   Pista: busca «SharedFlow vs StateFlow one-off events».
4. ¿Qué es Kotlin Symbol Processing (KSP) y qué bibliotecas de Android lo usan para generar código?
   Pista: busca «KSP Room Hilt».
5. ¿Qué son los *Baseline Profiles* y por qué mejoran el arranque de una app con Compose?
   Pista: busca «Baseline Profiles Compose startup».

## Para saber más

### Para saber más

- [Null safety](https://kotlinlang.org/docs/null-safety.html) · la nulabilidad en la documentación de Kotlin, con cada operador y sus ejemplos, en inglés
- [Coroutines guide](https://kotlinlang.org/docs/coroutines-guide.html) · la guía oficial de corrutinas, Flow y la concurrencia estructurada, en inglés
- [Thinking in Compose](https://developer.android.com/develop/ui/compose/mental-model) · el modelo mental de Compose: funciones composables, recomposición y sus reglas, en inglés
- [ViewModel overview](https://developer.android.com/topic/libraries/architecture/viewmodel) · el ViewModel, su alcance y cómo expone el estado con StateFlow, en inglés
- [Navigation 3](https://developer.android.com/guide/navigation/navigation-3) · la pila de navegación como una lista que controla la app, con NavDisplay, en inglés

---

# Multiplataforma: Flutter, React Native, Kotlin Multiplatform y .NET MAUI

*Esteban Arango ya escribió la tarjeta de un producto en SwiftUI y en Compose, dos veces la misma pantalla. Este capítulo la escribe una vez más en cada uno de los cuatro frameworks multiplataforma que se ven en las ofertas de trabajo: Flutter, que dibuja cada píxel con su propio motor; React Native y .NET MAUI, que piden al sistema sus controles nativos; y Kotlin Multiplatform, que comparte solo la lógica y deja la pantalla nativa. La lógica de la tarjeta y del carrito es la misma en JavaScript, Dart, Kotlin y C#, y da los mismos 90,80 USD del pedido 60234 de Renata Ortiz; lo que cambia es quién dibuja, cómo se llega a la cámara o a la batería y cuánto se comparte de verdad.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aplicaciones-moviles/04-multiplataforma.html.

## Tres estrategias: dibujar con su propio motor, usar componentes nativos o compartir solo la lógica

En los capítulos [2](https://aaramirez.github.io/aplicaciones-moviles/02-ios.html) y [3](https://aaramirez.github.io/aplicaciones-moviles/03-android.html), Esteban Arango, el desarrollador móvil de Tienda Ejemplo, construyó la pantalla del catálogo dos veces: en Swift con SwiftUI y en Kotlin con Compose. Cada cambio se hace dos veces, se prueba dos veces y, a veces, sale distinto. Las herramientas **multiplataforma** (*cross-platform*) prometen escribir una vez y entregar dos apps compiladas, una para la App Store y otra para Google Play. La pregunta es qué se escribe una vez y qué no.

> **Imagínalo así.** Una editorial quiere publicar el mismo libro en dos países. Puede imprimirlo ella misma con su propia imprenta y mandar los ejemplares terminados: el libro se ve idéntico en los dos. Puede mandar el manuscrito a una imprenta local en cada país, que lo compone con sus propios tipos y papel: el texto es el mismo, pero cada edición tiene el aspecto de su país. O puede compartir solo la investigación y que un autor de cada país escriba su edición: el contenido de fondo es uno, la redacción es local.

Esas son las tres estrategias, y cada framework elige una:

1. **Motor propio** (*own rendering engine*). El framework trae su propio motor de dibujo y pinta cada píxel de la pantalla en una superficie que le presta el sistema. Es **Flutter**, de Google: la tarjeta es igual en iOS y en Android porque ninguno de los dos la dibuja.
2. **Componentes nativos** (*native components*). Se escribe una sola interfaz, pero cada elemento se traduce al control del sistema: un botón de React Native o de .NET MAUI se vuelve un `UIButton` en iOS y un botón de Android en Android. Son **React Native** (JavaScript) y **.NET MAUI** (C#).
3. **Lógica compartida** (*shared logic*). Se comparten el modelo de datos, las reglas y el cliente de la API, y la interfaz puede quedarse nativa: SwiftUI en iOS y Compose en Android. Es **Kotlin Multiplatform**, de JetBrains, que además ofrece una interfaz compartida opcional.

*Diagrama: **Tres estrategias, cuatro filas.** Cada columna es una estrategia y cada fila, una capa de la app. En verde, lo que se escribe una vez; en gris, lo que cambia en cada sistema. Flutter comparte interfaz y lógica, y pinta con Impeller; React Native y .NET MAUI también, pero cada componente se vuelve una vista nativa; Kotlin Multiplatform comparte solo la lógica, o también la interfaz con Compose Multiplatform.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/04-multiplataforma.html#04-diagrama-1))

Para comparar con justicia, la carpeta `cap04_multiplataforma/` del proyecto tiene una sola lógica escrita en cuatro lenguajes. `tarjeta.mjs` es la referencia: pasa el precio que llega como texto (`"22.90"`) a centavos enteros, para que las sumas no pierdan decimales, arma el texto de la tarjeta y suma el carrito. Las versiones en Dart, Kotlin y C# hacen lo mismo con los mismos nombres: lo único que cambia de una sección a otra es la interfaz.

### Práctica (en la terminal): El mismo catálogo en JavaScript y en Dart

Vas a pedir los productos a la API del curso y a dibujar las tarjetas en la terminal, primero con Node y después, si tienes el SDK de Dart, con Dart puro. Necesitas Node 22.18 o más nuevo; el proyecto no tiene dependencias, así que no hace falta `npm install`.

```
# Windows (PowerShell)
curl.exe -L -o tienda-movil.zip https://aaramirez.github.io/aplicaciones-moviles/tienda-movil.zip
tar -xf tienda-movil.zip
cd tienda-movil
npm run api

# macOS y Linux
curl -L -o tienda-movil.zip https://aaramirez.github.io/aplicaciones-moviles/tienda-movil.zip
unzip tienda-movil.zip
cd tienda-movil
npm run api
```

Deja esa terminal abierta. En otra, desde `tienda-movil`:

```
node cap04_multiplataforma/catalogo.mjs
node --test cap04_multiplataforma/tarjeta.test.mjs
dart run cap04_multiplataforma/dart/catalogo.dart
```

1. Compara las diez líneas del catálogo con los productos de `datos/tienda.json`.
2. Busca la línea `Carrito:` y el cuerpo del pedido.
3. Si tienes Dart ([dart.dev/get-dart](https://dart.dev/get-dart)), compara su salida con la de Node, línea por línea. Si no, sáltate el tercer comando.
4. Al terminar, detén la API con Ctrl+C.

**Qué observar:** Node imprime «Catálogo de Tienda Ejemplo (10 productos)», una línea por producto (`[ 40] Cafetera modelo A Cocina 22,90 USD`), `Carrito: 2 productos · 90,80 USD` y el cuerpo `{"clienteId":1042,"canal":"app","lineas":[…]}` del pedido de Renata. Las pruebas terminan con `ℹ tests 4` y `ℹ pass 4`. La versión en Dart, que pide la API con `dart:io` sin Flutter ni paquetes, imprime exactamente lo mismo, carácter por carácter (probado con Dart 3.14.2). Esa es la lógica que una app multiplataforma escribe una sola vez.

## Flutter y Dart: todo es un widget

**Flutter** es el kit de interfaz de Google. Su versión 1.0 se presentó el 4 de diciembre de 2018, y la versión estable vigente es la 3.50.1, del 20 de noviembre de 2026. Se programa en **Dart**, un lenguaje también de Google, con tipos, clases y `async`/`await`. Si vienes de JavaScript y TypeScript, se lee casi solo. Lo justo para la pantalla principal:

```
final nombre = 'Cafetera modelo A';  // no se reasigna (como const en JS)
var unidades = 0;                     // se reasigna
String? cupon;                        // el ? permite null; sin él, el compilador lo impide
int aCentavos(String monto) { … }     // tipos en los parámetros y el resultado
Future<void> cargar() async {          // Future es la promesa de Dart
  final r = await http.getUrl(uri);
}
final t = (titulo: 'Olla', precio: '67,90 USD');   // un record, desde Dart 3
print('${t.titulo}: ${t.precio}');                 // interpolación con $
```

Desde Dart 3, todo el código es seguro frente a `null` (*sound null safety*): un `String` nunca es `null`, como en Swift y Kotlin.

En Flutter, **todo es un widget** (*widget*): la tarjeta, el texto, el relleno, la fila, la pantalla entera y la app. Un widget es una descripción inmutable de un pedazo de interfaz, y se arma anidando widgets, como los componentes de React que [Aplicaciones web](https://aaramirez.github.io/aplicaciones-web/12-react.html) explica en detalle. La tarjeta de `flutter/main.dart` es un **`StatelessWidget`**, un widget sin estado propio: recibe el producto y avisa hacia arriba cuando tocan «Agregar».

```
class TarjetaProducto extends StatelessWidget {
  const TarjetaProducto({super.key, required this.producto,
      required this.enCarrito, required this.alAgregar});
  final Producto producto;
  final int enCarrito;
  final VoidCallback alAgregar;

  @override
  Widget build(BuildContext context) {
    return Card(
      child: Row(children: [
        Expanded(child: Column(children: [
          Text(producto.nombre),
          Text(producto.categoria),
          Text(formatoPrecio(producto.centavos)),
        ])),
        FilledButton(onPressed: alAgregar,
            child: Text(enCarrito == 0 ? 'Agregar' : 'Agregar ($enCarrito)')),
      ]),
    );
  }
}
```

El carrito vive en la pantalla, `Catalogo`, que es un **`StatefulWidget`**: guarda su estado en un objeto `State` que sobrevive entre dibujos. Cuando Renata toca «Agregar», el método `_agregar` llama a **`setState`**, que marca la pantalla como sucia; en el cuadro siguiente, Flutter vuelve a llamar a su `build` y construye la lista otra vez con los números nuevos. La lista es un `ListView.builder`, que solo crea las tarjetas que caben en la pantalla.

Que se cree todo de nuevo en cada toque suena caro, y no lo es, porque Flutter mantiene **tres árboles**. Los **widgets** son descripciones baratas que se tiran en cada `build`. Los **elementos** (*elements*) son el lugar que ocupa cada widget en la pantalla: se conservan mientras el tipo y la clave (`key`) del widget no cambien, y guardan el `State`. Los **objetos de render** (*render objects*) miden y pintan. Cuando llega un widget nuevo, su elemento compara y solo le pide al objeto de render lo que cambió. Un widget `const` es la misma instancia en cada `build`, y Flutter ni siquiera lo compara.

*Diagrama: **Los tres árboles de Flutter y el camino de un cuadro.** Los widgets de la tarjeta, los elementos que se reutilizan y los objetos de render, que no existen para todo widget (`TarjetaProducto` no pinta; su `Card` sí). Abajo, cada cuadro, 16,7 ms a 60 Hz: *build*, *layout*, *paint* y composición; Impeller entrega las capas a la GPU, con Metal en iOS y Vulkan u OpenGL en Android.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/04-multiplataforma.html#04-diagrama-2))

¿Y quién pinta? El motor de Flutter, que hoy es **Impeller**. Según la documentación oficial, Impeller es el único motor de dibujo en iOS y el predeterminado en Android desde la API 29 a partir de Flutter 3.27, y en macOS, Windows y Linux desde la 3.47; la web sigue con Skia. Su objetivo principal es un rendimiento predecible: compila todos sus *shaders* (los programitas que corren en la GPU) cuando se construye el motor, no en el teléfono la primera vez que hacen falta, que era una causa conocida de tirones en las animaciones con el motor anterior.

Un cambio reciente: desde Flutter 3.50, la biblioteca de Material incluida en el framework está obsoleta, y los widgets de Material y de estilo iOS (Cupertino) viven en los paquetes `material_ui` y `cupertino_ui`. Por eso `flutter/main.dart` importa `package:material_ui/material_ui.dart`; los tutoriales anteriores usan el import viejo, y `dart fix` lo migra.

> **Laboratorio interactivo: El árbol de widgets de Flutter: cambia un estado y mira qué se reconstruye**
>
> Toca «Agregar» en una de las tres tarjetas visibles y mira el árbol: qué widgets llamaron a su `build`, cuáles se crearon de nuevo, cuáles saltó Flutter por ser `const` y qué textos cambian de verdad en la pantalla. Cambia dónde vive el estado: en la pantalla, como en el proyecto; en cada tarjeta, y mira qué le pasa a la barra del total; o afuera, en un `ValueNotifier` que escucha solo lo que lo usa. Activa y desactiva `const`. Es un modelo simplificado, simulado en JavaScript con el catálogo de `flutter/main.dart`.
>
> Modelo simplificado del laboratorio, simulado en JavaScript con el catálogo de `flutter/main.dart`: tres tarjetas visibles. Cuenta lo que hace Flutter en el cuadro siguiente a tu toque; no mide tiempos.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-moviles/04-multiplataforma.html#04-lab-2

### Práctica (en el navegador): La pantalla del catálogo en DartPad

DartPad es el editor en línea oficial de Dart y Flutter: corre la app en el navegador, sin instalar nada y sin cuenta.

1. Abre [dartpad.dev](https://dartpad.dev), borra el ejemplo y pega el contenido de `cap04_multiplataforma/flutter/main.dart` del proyecto. Toca **Run**.
2. Toca «Agregar» en la Cafetera modelo A y en la Olla modelo E.
3. En `TarjetaProducto`, cambia `FilledButton` por `OutlinedButton` y toca **Reload**: el estado se conserva (es la recarga en caliente, *hot reload*).

**Qué observar:** la pestaña Problems queda en 0 y la vista muestra «Catálogo» con las diez tarjetas, cada una con nombre, categoría, precio en negrita y su botón. Después de los dos toques, los botones dicen «Agregar (1)» y la barra de abajo, «2 productos · 90,80 USD», la misma cifra de la terminal (probado el 4 de diciembre de 2026 con Flutter 3.50.1 y Dart 3.14.0). Con la recarga en caliente, los botones cambian de estilo pero el carrito sigue con sus dos productos: Flutter reemplazó los widgets y conservó los elementos con su `State`.

## React Native: JavaScript con componentes nativos y la nueva arquitectura

**React Native** nació en Meta (entonces Facebook), que lo publicó como código abierto en 2015, y desde el 24 de febrero de 2026 pertenece a la React Foundation de la Linux Foundation. Su promesa es la de React: la interfaz como función del estado, escrita en JavaScript o TypeScript con JSX. Si ya sabes React, sabes la mitad. La otra mitad es que no hay HTML: en lugar de `<div>` y `<p>` hay **componentes nativos** (*core components*) que se convierten en las vistas del sistema al correr. `<View>` es un `UIView` en iOS y un `ViewGroup` en Android, y `<Text>`, la vista de texto de cada uno.

La tarjeta de `react-native/TarjetaProducto.jsx` se ve así:

```
export function TarjetaProducto({ producto, enCarrito, alAgregar }) {
  const precio = formatoPrecio(producto.centavos);
  return (
    <View style={estilos.tarjeta}>
      <View style={estilos.textos} accessible
            accessibilityLabel={`${producto.nombre}, ${producto.categoria}, ${precio}`}>
        <Text style={estilos.nombre}>{producto.nombre}</Text>
        <Text>{producto.categoria}</Text>
        <Text style={estilos.precio}>{precio}</Text>
      </View>
      <Pressable onPress={alAgregar} accessibilityRole="button">
        <Text>{enCarrito === 0 ? "Agregar" : `Agregar (${enCarrito})`}</Text>
      </Pressable>
    </View>
  );
}
```

Los estilos son objetos de JavaScript con los nombres de CSS en *camelCase* (`borderRadius`, `paddingHorizontal`) y el diseño es *flexbox*, con una diferencia que despista al principio: la dirección por omisión es la columna, no la fila. La sombra delata la estrategia: en iOS se pide con `shadowColor` y `shadowOpacity`, y en Android con `elevation`, porque la pone el sistema y cada uno tiene la suya. El estado del carrito vive en `App.jsx` con `useState`, igual que en la web ([Frontend, capítulo 4](https://aaramirez.github.io/frontend/04-estado.html)), y la lista es una `FlatList`, que como `ListView.builder` solo crea las filas visibles.

El JavaScript corre en **Hermes**, un motor de JavaScript hecho para móviles, y la pregunta interesante es cómo habla con las vistas nativas. En la arquitectura original, por un **puente** (*bridge*): cada llamada se convertía en un mensaje JSON, viajaba en lotes y de forma asincrónica, y del otro lado se volvía a leer. Nada podía ser sincrónico, ni siquiera medir una vista. La **nueva arquitectura** quita el puente:

- **JSI** (*JavaScript Interface*, interfaz de JavaScript) deja que el código de JavaScript guarde referencias directas a objetos de C++, y al revés, sin serializar nada.
- **Fabric** es el renderizador nuevo, escrito en C++: arma el árbol de vistas y puede medir y actualizar de forma sincrónica cuando hace falta.
- Los **TurboModules** son los módulos nativos nuevos: se cargan la primera vez que se usan, no todos al arrancar.
- **Codegen** genera el código que une los dos lados a partir de una especificación escrita en TypeScript, para que los tipos coincidan.

La nueva arquitectura es la predeterminada desde la versión 0.76 (octubre de 2024) y la única desde la 0.82 (octubre de 2025), en la que apagarla ya no tiene efecto. Hermes V1 es el motor por omisión desde la 0.84 (febrero de 2026), y la versión vigente es la 0.88, del 19 de octubre de 2026.

*Diagrama: **De un puente a JSI.** Arriba, apagada, la arquitectura vieja: mensajes JSON por un puente, en lotes. Abajo, la nueva: Hermes ejecuta el JavaScript, JSI le da referencias directas al núcleo de C++, Fabric arma las vistas nativas y los TurboModules llegan a las API del sistema. Codegen genera las interfaces desde una especificación en TypeScript.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/04-multiplataforma.html#04-diagrama-3))

La documentación oficial recomienda empezar con un framework, y el más usado es **Expo**, con compilación en la nube y módulos para la cámara, la ubicación o las notificaciones. Para probar la tarjeta sin instalar nada sirve **Expo Snack** ([snack.expo.dev](https://snack.expo.dev)): la vista **Web** corre sin cuenta, aunque guardar el proyecto o abrirlo en el teléfono con Expo Go pide iniciar sesión. El README de la carpeta dice cómo pegar los dos archivos. Probado el 4 de diciembre de 2026 con Expo SDK 56 en la vista web: las mismas diez tarjetas y los mismos 90,80 USD.

> **Laboratorio interactivo: El mismo widget de la tarjeta de un producto en Flutter y en React Native, lado a lado**
>
> Dos teléfonos con el catálogo: a la izquierda, la versión de Flutter; a la derecha, la de React Native. Toca «Agregar» en cualquiera y mira cómo los dos reflejan el mismo carrito. Cambia el teléfono de iOS a Android y mira qué cambia en cada uno; activa el interruptor «Avisarme si la cafetera baja», agranda la letra del sistema y resalta una parte de la tarjeta para ver su código en Dart y en JSX. Debajo de cada teléfono, lo que el sistema ve de verdad: una superficie o una docena de vistas. Simulado en JavaScript.
>
> Simulado en JavaScript: los dos teléfonos imitan cómo se verían el código de Flutter y el de React Native del proyecto (carpeta `cap04_multiplataforma`). El carrito es uno solo; toca «Agregar» en cualquiera de los dos.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-moviles/04-multiplataforma.html#04-lab-1

## Kotlin Multiplatform: lógica compartida e interfaz nativa o compartida

**Kotlin Multiplatform** (KMP) parte de otra pregunta: ¿y si lo que conviene compartir no es la pantalla, sino todo lo que hay detrás? El modelo del pedido, el cálculo del total, las reglas, el cliente de la API y la caché suelen ser la mitad del código de una app, y la mitad con más errores. KMP es de JetBrains, la empresa que creó Kotlin, y se declaró estable con Kotlin 1.9.20, el 1 de noviembre de 2023. Hoy la versión de Kotlin es la 2.5.0, del 2 de diciembre de 2026.

Un proyecto de KMP se parte en **conjuntos de fuentes** (*source sets*). `commonMain` tiene el Kotlin común, que compila para todas las plataformas; `androidMain` e `iosMain` tienen lo que es propio de cada una. Para Android, el código común se compila como Kotlin de siempre; para iOS, **Kotlin/Native** lo compila a código de máquina y lo entrega como un *framework* de Apple que Swift importa como cualquier otro. En el proyecto, `kmp/shared/src/commonMain` tiene dos archivos: `Modelo.kt`, con `Producto`, `PedidoNuevo` y `totalCarrito`, y `ClienteApi.kt`, que habla con la API de pedidos de [Backend y APIs](https://aaramirez.github.io/backend/14-lineamientos.html):

```
fun interface Transporte {
    suspend fun enviar(metodo: String, ruta: String, cuerpo: String?,
                       cabeceras: Map<String, String>): Respuesta
}

class ClienteApi(private val transporte: Transporte) {
    private val json = Json { ignoreUnknownKeys = true; encodeDefaults = true }

    suspend fun productos(): List<Producto> =
        json.decodeFromString<Sobre<List<Producto>>>(pedir("GET", "/api/v1/productos")).data

    suspend fun crearPedido(pedido: PedidoNuevo, claveIdempotencia: String): Pedido = …
}
```

El cliente no sabe cómo se hace una petición HTTP en cada sistema: recibe un `Transporte`. En una app real ese papel lo cumple **Ktor**, la biblioteca HTTP multiplataforma de JetBrains, con un motor distinto en cada plataforma. La documentación de KMP recomienda justamente esto, una interfaz, antes que su otro mecanismo: declarar en `commonMain` una función **`expect`** («espero que exista») y escribir en cada plataforma su **`actual`**. La interfaz permite varias implementaciones y una falsa en las pruebas.

Como `commonMain` solo usa la biblioteca estándar, kotlinx.serialization y kotlinx.coroutines, el curso lo compila como Kotlin de la JVM, sin Android Studio, con un `jvmMain/Main.kt` que pone un transporte hecho con `java.net.http`. Contra la API del proyecto, imprime el mismo catálogo y después (probado con Kotlin 2.5.0):

```
Carrito: 2 productos · 90,80 USD
Pedido 60234: creado, canal app, 90,80 USD
Reintento con la misma clave: pedido 60234 (no se creó otro)
Pedido vacío: 422 pedido-invalido, traceId 16 caracteres
```

La primera vez que lo corrimos, la tercera línea decía «canal web». kotlinx.serialization, por omisión, no escribe los campos que tienen su valor por omisión, y `canal: String = "app"` no viajaba; la API, sin canal, asumía la web. Lo arregló `encodeDefaults = true`. Se corrige una vez en `commonMain` y queda corregido en Android y en iOS, y solo lo encuentra una prueba contra la API real.

¿Y la pantalla? Hay dos caminos. El primero es dejarla nativa: SwiftUI en iOS y Compose en Android, como en los capítulos 2 y 3, las dos llamando al mismo `ClienteApi`. El segundo es **Compose Multiplatform**, la versión de Jetpack Compose de JetBrains que corre en Android, iOS, escritorio y web. Su versión para iOS es estable desde la 1.8.0, de mayo de 2025, y la vigente es la 1.13.0, del 1 de diciembre de 2026. En `kmp/composeApp/` está la misma tarjeta como función `@Composable` en `commonMain`, y en `iosMain` la función que la envuelve en un controlador de vista de UIKit con `ComposeUIViewController`.

*Diagrama: **Un proyecto de Kotlin Multiplatform para la tienda.** En verde, `commonMain` con el modelo y el cliente de la API. Debajo, el transporte de cada plataforma: Ktor con OkHttp en Android, Ktor con Darwin en iOS (un *framework* de Kotlin/Native) y `java.net.http` en la JVM, la prueba del curso. A la derecha, la interfaz: A, nativa; B, Compose Multiplatform.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/04-multiplataforma.html#04-diagrama-4))

### Práctica (en el navegador): La lógica del carrito en Kotlin Playground

Kotlin Playground es el editor en línea oficial de Kotlin: compila y corre en un servidor de JetBrains, sin cuenta.

1. Abre [play.kotlinlang.org](https://play.kotlinlang.org), borra el ejemplo y pega `cap04_multiplataforma/kmp/playground.kt` del proyecto. Toca **Run**.
2. En `main`, cambia `agregar(carrito, 88)` por `agregar(agregar(carrito, 88), 88)` y vuelve a correr.
3. Cambia `formatoPrecio(123450)` por `formatoPrecio(5)`.

**Qué observar:** la primera corrida imprime cuatro tarjetas en texto (`Cafetera modelo A · Cocina · 22,90 USD`), `Carrito: 2 productos · 90,80 USD`, `Con un parlante más: 3 productos · 170,70 USD` y `1.234,50 USD` (probado con Kotlin 2.5.0). Con dos parlantes, la línea dice `4 productos · 250,60 USD`. `formatoPrecio(5)` da `0,05 USD`: el relleno con ceros de `padStart` es el mismo que el de la versión en JavaScript. Es Kotlin común, sin nada de Android: por eso corre igual en el Playground, en la JVM y, compilado por Kotlin/Native, en un iPhone.

## .NET MAUI: C# en el teléfono

**.NET MAUI** (*.NET Multi-platform App UI*) es el framework de Microsoft para hacer apps de Android, iOS, macOS y Windows con C# y XAML desde un solo proyecto. Es la evolución de **Xamarin.Forms**: la primera versión estable salió el 23 de mayo de 2022, y el soporte de Xamarin, todos sus SDK incluido Xamarin.Forms, terminó el 1 de mayo de 2024. La versión vigente es .NET MAUI 11, del 10 de noviembre de 2026, con soporte hasta el 9 de mayo de 2028; la 10 lo tiene hasta el 11 de mayo de 2027.

Su estrategia es la de los componentes nativos, con una pieza propia: el **handler** (*manejador*). Cada control de MAUI es una vista virtual, y un handler por plataforma la traduce a un control nativo: según Microsoft Learn, un `Button` de MAUI es un `UIButton` en iOS y un `MaterialButton` en Android. La interfaz se escribe en **XAML** (*Extensible Application Markup Language*), un XML para describir pantallas, con **enlaces de datos** (*data binding*) a un modelo de vista en C#. Así queda la tarjeta en `maui/Views/CatalogoPage.xaml`:

```
<DataTemplate x:DataType="vm:FilaProducto">
  <Border Margin="16,6" Padding="12" StrokeShape="RoundRectangle 12">
    <Grid ColumnDefinitions="*,Auto">
      <VerticalStackLayout SemanticProperties.Description="{Binding Producto.EtiquetaAccesible}">
        <Label Text="{Binding Producto.Nombre}" FontSize="16" />
        <Label Text="{Binding Producto.Categoria}" />
        <Label Text="{Binding Producto.TextoPrecio}" FontAttributes="Bold" />
      </VerticalStackLayout>
      <Button Grid.Column="1" Text="{Binding TextoBoton}"
              Command="{Binding … AgregarCommand}" CommandParameter="{Binding .}" />
    </Grid>
  </Border>
</DataTemplate>
```

`{Binding Producto.Nombre}` dice «este texto es la propiedad `Nombre` del producto de la fila»; cuando el modelo de vista avisa que algo cambió (con `INotifyPropertyChanged`, en `CatalogoViewModel.cs`), la etiqueta se actualiza sola. `x:DataType` activa los enlaces compilados, que detectan un nombre mal escrito al compilar y no en el teléfono de Renata. Es el patrón MVVM, que el [capítulo 8](https://aaramirez.github.io/aplicaciones-moviles/08-patrones-moviles.html) compara con los demás.

Dos cosas más conviene saber. En .NET MAUI 11, el entorno de ejecución por omisión pasó a ser CoreCLR en todas las plataformas, y Mono, el de Xamarin, ya no se admite. Y compilar para iOS, como en los otros tres, exige un Mac con Xcode. El curso no tiene SDK de .NET, así que `maui/` es código para leer, revisado contra la documentación de Microsoft Learn.

## Acceso al hardware: canales de plataforma y módulos nativos

Tarde o temprano, la app necesita algo que el framework no trae: un lector de códigos de barras de un proveedor, la API de pagos con el teléfono o algo tan simple como saber cuánta batería queda. Esteban quiere que el catálogo descargue fotos pequeñas cuando la batería baja del 25 %. Cada framework tiene su puerta hacia el código nativo.

En Flutter es el **canal de plataforma** (*platform channel*). Dart manda un mensaje por un canal con nombre, el motor lo codifica en binario con `StandardMessageCodec` y lo entrega al código de la app en Kotlin o Swift, que responde. Todo es asincrónico, para que la interfaz nunca espere:

```
static const canal = MethodChannel('tienda/bateria');
final nivel = await canal.invokeMethod<int>('nivel');   // Dart
```

```
MethodChannel(flutterEngine.dartExecutor.binaryMessenger, "tienda/bateria")
    .setMethodCallHandler { llamada, resultado ->       // corre en el hilo principal
        if (llamada.method == "nivel") resultado.success(nivelDeBateria())
        else resultado.notImplemented()
    }
```

Un `MethodChannel` no comprueba tipos: si un lado manda un texto y el otro espera un número, el error aparece en el teléfono. Por eso la documentación de Flutter recomienda, para proyectos nuevos, **Pigeon**, que genera los dos lados con tipos a partir de una definición en Dart, y **FFIgen** y **JNIgen**, que llaman directamente a bibliotecas de C, Kotlin o Java sin pasar por mensajes.

*Diagrama: **Un canal de plataforma, paso a paso.** ① El widget llama a `invokeMethod('nivel')` y sigue dibujando. ② El motor entrega un mensaje binario en el hilo principal. ③ El manejador en Kotlin o Swift pregunta al sistema. ④ El sistema responde 23 %. ⑤ El manejador llama a `result.success(23)`. ⑥ El `Future` se completa y `setState` pide fotos pequeñas. A la derecha, lo mismo en los otros tres.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/04-multiplataforma.html#04-diagrama-5))

En React Native, la puerta es un **Turbo Native Module**. Se escribe una especificación en TypeScript que extiende `TurboModule`, Codegen genera las interfaces de Android e iOS, y del lado nativo se implementan los métodos. Desde JavaScript se obtiene con `TurboModuleRegistry.getEnforcing` y se llama como una función; gracias a JSI, la llamada puede ser sincrónica. Expo ofrece además su propia forma de escribir módulos en Swift y Kotlin, la Expo Modules API.

En Kotlin Multiplatform no hay puerta, porque no hay un mundo aparte: `androidMain` es Kotlin de Android y puede llamar a `BatteryManager` directamente, e `iosMain` llama a las API de Apple que Kotlin/Native expone. Se declara la interfaz en `commonMain` y cada plataforma pone su implementación, como el `Transporte` de la sección anterior.

En .NET MAUI, muchas cosas ya vienen en su API multiplataforma (la batería, la red, los sensores, el almacenamiento seguro de claves). Para lo demás, C# puede llamar a la API nativa de cada sistema con **compilación condicional** (`#if ANDROID … #elif IOS … #endif`) o con **clases parciales**: la firma en el código común y una implementación por plataforma en `Platforms/Android` y `Platforms/iOS`.

## Rendimiento, tamaño de la app y madurez del ecosistema

Las comparaciones de rendimiento y tamaño envejecen rápido y dependen de la app, el teléfono y la versión. Este curso no da cifras que no haya medido: explica qué las determina y cómo medirlas.

**Rendimiento.** La pantalla se redibuja 60 veces por segundo, o 120 en los teléfonos con pantallas rápidas: cada cuadro tiene 16,7 ms, u 8,3. Un tirón (*jank*) es un cuadro que no llegó a tiempo. Flutter controla todo el camino hasta la GPU, y con Impeller ya no compila *shaders* en el teléfono. React Native corre la lógica en JavaScript y deja el dibujo al sistema; con JSI y Fabric se quitó el cuello de botella del puente. Kotlin Multiplatform con interfaz nativa rinde como la app nativa, porque la interfaz lo es. En los cuatro, los problemas reales suelen ser listas que crean todas las filas, imágenes sin achicar, trabajo pesado en el hilo principal y redibujar de más.

**Tamaño.** Una app multiplataforma lleva dentro algo que la nativa no: Flutter, su motor y el código de Dart compilado; React Native, Hermes y su núcleo; MAUI, el entorno de .NET. Kotlin Multiplatform con interfaz nativa suma solo la biblioteca compartida. Para medir, las herramientas oficiales son `flutter build apk --analyze-size`, el analizador de APK de Android Studio, el informe de adelgazamiento (*App Thinning Size Report*) de Xcode y la consola de cada tienda. Mide siempre la versión de producción: la de depuración no es representativa. Cómo se firma y se sube esa versión está en el [capítulo 10](https://aaramirez.github.io/aplicaciones-moviles/10-pruebas-y-publicacion.html).

**Madurez del ecosistema.** Pesa tanto como la técnica. ¿Hay una biblioteca mantenida para el lector de códigos, los pagos o los mapas que necesitas? Flutter tiene pub.dev; React Native, npm y los módulos de Expo; Kotlin Multiplatform, las bibliotecas de Maven marcadas como multiplataforma; MAUI, NuGet. ¿Quién mantiene el framework, y con qué calendario de soporte? ¿Qué sabe tu equipo? Quien escribe React arranca rápido con React Native; quien escribe Kotlin, con Kotlin Multiplatform; quien escribe C#, con MAUI. Y todos obligan, alguna vez, a bajar a Swift y a Kotlin.

*Diagrama: **Los cuatro, frente a frente, en diciembre de 2026.** Estrategia, lenguaje, qué se comparte, quién dibuja, versión vigente y quién lo mantiene. Las versiones salen de las notas de lanzamiento oficiales: Flutter 3.50.1 (20 de noviembre), React Native 0.88 (19 de octubre), Kotlin 2.5.0 (2 de diciembre), Compose Multiplatform 1.13.0 (1 de diciembre) y .NET MAUI 11 (10 de noviembre).* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/04-multiplataforma.html#04-diagrama-6))

> **En la práctica.** Los equipos rara vez se arrepienten del framework por el rendimiento: se arrepienten cuando eligieron sin mirar al equipo ni a las bibliotecas que necesitaban. Un patrón común en apps que ya existen en Swift y Kotlin es empezar por Kotlin Multiplatform solo para el cliente de la API y el modelo, sin tocar las pantallas, y medir si vale la pena seguir. Otro es usar Flutter o React Native en una parte nueva de la app, una sola pantalla, mientras el resto sigue nativo; los dos lo permiten. Lo que no se ahorra es probar la interfaz en un iPhone y en un Android, con letra grande y sin red (capítulos [6](https://aaramirez.github.io/aplicaciones-moviles/06-ciclo-de-vida.html) y [7](https://aaramirez.github.io/aplicaciones-moviles/07-datos-sin-conexion.html)).

## Lo que te llevas

**Compartir código hasta donde la experiencia nativa lo permite.** Flutter dibuja cada píxel con Impeller, con widgets inmutables que se reconstruyen sobre elementos que se conservan. React Native y .NET MAUI escriben una interfaz que se vuelve controles del sistema, por JSI y Fabric o por handlers. Kotlin Multiplatform comparte el modelo y el cliente de la API en `commonMain` y deja la interfaz nativa o la comparte con Compose Multiplatform. Para el hardware, cada uno tiene su puerta. Se elige por el equipo, las bibliotecas y cuánto tiene que sentirse nativa la app, y el tamaño y el rendimiento se miden en la versión de producción propia. El capítulo siguiente va un paso más allá: la web dentro de una app y la web que se instala.

## Pruébate

### Pruébate

- **¿Por qué la tarjeta de Flutter se ve igual en iOS y en Android, y la de React Native no del todo?**
  Respuesta: Porque Flutter la dibuja con su propio motor, Impeller, en una superficie que le presta el sistema; React Native traduce cada componente a la vista nativa de cada sistema, que trae su propio aspecto (el interruptor, la sombra).
- **Si `setState` hace que Flutter cree de nuevo todos los widgets de la pantalla, ¿por qué no es lento?**
  Respuesta: Porque los widgets son descripciones baratas; los elementos se conservan y comparan, y solo se mide y repinta lo que cambió. Los widgets `const` ni siquiera se comparan.
- **¿Qué problema de la arquitectura vieja de React Native resolvió JSI?**
  Respuesta: Que todo pasaba por un puente que serializaba mensajes JSON en lotes y de forma asincrónica; con JSI, el JavaScript tiene referencias directas a objetos de C++ y puede llamar de forma sincrónica.
- **En Kotlin Multiplatform, ¿dónde va el código que pide la batería en Android, y dónde el que calcula el total del carrito?**
  Respuesta: El de la batería en `androidMain`, porque usa una API de Android; el del total en `commonMain`, porque es Kotlin común que sirve en todas las plataformas.
- **¿Qué recomienda la documentación de Flutter, para proyectos nuevos, en lugar de un `MethodChannel` a mano, y por qué?**
  Respuesta: Pigeon, que genera los dos lados con tipos, o FFIgen y JNIgen, que llaman directo a bibliotecas nativas; un `MethodChannel` no comprueba tipos y los errores aparecen en el teléfono.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un *shader* y por qué compilarlo la primera vez que se usa provoca un tirón visible en una animación?
   Pista: busca «shader compilation jank» en la documentación de Flutter.
2. ¿Qué diferencia hay entre compilar antes de tiempo (*AOT*) y justo a tiempo (*JIT*), y por qué iOS no permite JIT en las apps de la tienda?
   Pista: busca «iOS JIT restriction dynamic code signing».
3. ¿Qué es un *isolate* de Dart y en qué se parece y en qué no a un hilo o a un Web Worker?
   Pista: busca «Dart isolates concurrency».
4. ¿Qué es el código de bytes (*bytecode*) de Hermes y qué gana una app al llevar el JavaScript ya compilado a bytecode?
   Pista: busca «Hermes bytecode precompilation».
5. ¿Qué es una actualización por aire (*over-the-air update*), como EAS Update de Expo, y qué dicen las reglas de las tiendas sobre cambiar el código de una app sin una versión nueva?
   Pista: busca «App Store Review Guidelines 2.5.2» y «EAS Update».

## Para saber más

### Para saber más

- [Impeller rendering engine](https://docs.flutter.dev/perf/impeller) · el motor de Flutter, en qué plataformas es el predeterminado y cómo apagarlo, en inglés
- [Flutter architectural overview](https://docs.flutter.dev/resources/architectural-overview) · los widgets, los elementos, los objetos de render y el camino de un cuadro, en inglés
- [About the New Architecture](https://reactnative.dev/architecture/landing-page) · JSI, Fabric y los TurboModules en la documentación de React Native, en inglés
- [React Native 0.82: A New Era](https://reactnative.dev/blog/2025/10/08/react-native-0.82) · la versión que dejó solo la nueva arquitectura, en inglés
- [Kotlin Multiplatform: supported platforms](https://kotlinlang.org/docs/multiplatform/supported-platforms.html) · qué es estable en cada plataforma, para KMP y para Compose Multiplatform, en inglés
- [What is .NET MAUI?](https://learn.microsoft.com/en-us/dotnet/maui/what-is-maui) · la arquitectura de MAUI, los handlers y el proyecto único, en Microsoft Learn, en inglés
- [Writing custom platform-specific code](https://docs.flutter.dev/platform-integration/platform-channels) · los canales de plataforma, Pigeon y los hilos, en inglés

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

---

# Ciclo de vida, permisos y notificaciones

*Renata arma su carrito en la app de Tienda Ejemplo, contesta una llamada, abre la cámara para fotografiar un recibo y vuelve veinte minutos después. Mientras tanto, el sistema pudo pausar la app, congelarla o cerrarla para darle memoria a otra, sin avisarle a nadie. Este capítulo enseña a Esteban Arango a construir una app que sobrevive a eso: los estados del ciclo de vida en iOS y en Android, el estado que se guarda y se restaura, el giro de la pantalla, los permisos pedidos en el momento justo y el «no» aceptado, el trabajo en segundo plano y sus límites, el recorrido de la notificación «Tu pedido 59521 salió» por APNs y FCM, y el enlace profundo que abre el detalle del pedido. Todo se ve también en el navegador, con una página que se corre de verdad.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aplicaciones-moviles/06-ciclo-de-vida.html.

## El ciclo de vida en iOS y en Android: activa, en segundo plano, suspendida y cerrada

Esteban Arango ya tiene la pantalla del carrito de la app de Tienda Ejemplo en Swift y en Kotlin, como vieron los [capítulos 2](https://aaramirez.github.io/aplicaciones-moviles/02-ios.html) y [3](https://aaramirez.github.io/aplicaciones-moviles/03-android.html). En el simulador funciona: agrega la «Cafetera modelo A» y la «Olla modelo E» y muestra 90,80 USD. Pero Renata Ortiz usa un teléfono con poca memoria libre y una batería que el sistema cuida como si fuera suya. Agrega los dos productos, contesta una llamada, abre la cámara y al rato vuelve a la tienda. ¿Sigue ahí su carrito?

> **Imagínalo así.** Piensa en un hotel con pocas habitaciones. El huésped que está en su cuarto tiene prioridad. El que salió a pasear conserva su habitación un rato, pero si llega alguien y no hay lugar, el administrador vacía el cuarto del ausente sin llamarlo. El huésped sensato deja la maleta hecha cada vez que sale. Una app es ese huésped, el sistema operativo es el administrador y la maleta hecha es el estado guardado.

El **ciclo de vida** (*lifecycle*) es la lista de estados por los que pasa una app desde que se abre hasta que desaparece, y los avisos que el sistema le da en cada cambio. En un teléfono, el sistema decide, y la app solo se entera de una parte.

**En iOS**, desde iOS 13 la unidad del ciclo de vida es la **escena** (*scene*), una instancia de la interfaz de la app. La documentación de Apple (*Managing your app's life cycle*) describe cinco: **no conectada** (*unattached*), **en primer plano e inactiva** (*foreground inactive*), **en primer plano y activa** (*foreground active*), **en segundo plano** (*background*) y **suspendida** (*suspended*). Cuando la persona sale de la app, la escena pasa a segundo plano y, poco después, a suspendida: sigue en memoria, pero no corre código. Y la frase que importa: el sistema puede desconectar una escena en segundo plano o suspendida en cualquier momento para recuperar recursos. SwiftUI resume todo en tres valores de **`scenePhase`**: `.active`, `.inactive` y `.background`. La documentación de `ScenePhase` advierte que, al entrar en `.background`, hay que esperar que la app termine poco después.

```
@Environment(\.scenePhase) private var fase

// en la escena de la app:
.onChange(of: fase) { _, nueva in
    if nueva == .background { carrito.guardar() }   // quizás no vuelva a correr
}
```

**En Android**, la pantalla es una **`Activity`** y su ciclo tiene seis callbacks: `onCreate`, `onStart`, `onResume`, `onPause`, `onStop` y `onDestroy`, más `onRestart` al volver de detenida. Según la guía oficial, `onPause` es la primera señal de que la persona se va y es tan breve que no conviene guardar ahí; `onStop` llega cuando ya no se ve y es el lugar para el trabajo de cierre pesado; `onDestroy`, cuando termina o cuando el sistema la recrea por un cambio de configuración. Con Compose, la lógica no va en esos métodos sino en componentes que observan el ciclo, como `collectAsStateWithLifecycle`.

*Diagrama: **Los estados del ciclo de vida en iOS y en Android.** A la izquierda, iOS: la escena pasa de no conectada a inactiva y a activa; una llamada la devuelve a inactiva; al salir va a segundo plano y poco después a suspendida, donde no corre código. Desde segundo plano o suspendida, una flecha naranja vuelve a no conectada: el sistema la desconecta sin aviso. Al lado, las tres fases de `scenePhase`. A la derecha, Android: creada, iniciada, reanudada, pausada, detenida y destruida, unidas por sus callbacks, con `onRestart` de detenida a iniciada. Desde detenida, una flecha punteada naranja lleva a «proceso muerto, sin ningún callback». Abajo, la regla de las dos plataformas.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/06-ciclo-de-vida.html#06-diagrama-1))

Las dos plataformas comparten la parte incómoda: **la muerte del proceso** (*process death*). Cuando falta memoria, Android termina el proceso entero, y la probabilidad depende del estado: según la guía oficial, es la más baja en primer plano y alta para una app detenida en el fondo. Esa muerte **no llama a ningún callback**: `onDestroy` no llega. iOS hace lo mismo con una app suspendida. Por eso lo importante se guarda al salir del primer plano (`.background`, `onStop`).

En la web pasa lo mismo, en pequeño. La **Page Lifecycle API**, cuyos eventos nuevos llegaron con Chrome 68, define los estados de una página: **activa** (visible y con foco), **pasiva** (visible sin foco), **oculta**, **congelada** (el navegador suspende sus tareas), **terminada** y **descartada** (el navegador la sacó de la memoria). Los eventos son `focus`, `blur`, `visibilitychange` y `pagehide`, más `freeze` y `resume`, que hoy solo tienen Chrome y Edge. La guía de Chrome da el mismo consejo que Apple y Google: tratar el estado oculto como el probable final de la sesión y guardar ahí. Y pide no usar nunca el evento `unload`.

*Diagrama: **El ciclo de vida de una página web y su par en el teléfono.** Cinco estados en fila: activa, pasiva, oculta, congelada y descartada, con los eventos entre ellos (`blur` y `focus`, `visibilitychange`, `freeze` y `resume`, que solo existen en Chrome y Edge; entre congelada y descartada no hay evento). Desde oculta, `pagehide` lleva a terminada. Una marca azul en oculta dice «guardar aquí, en `sessionStorage`». Abajo, el par de cada estado en el teléfono: primer plano, inactiva o pausada, segundo plano, suspendida y muerte del proceso. Al pie: cerrar la pestaña es como cerrar la app desde las recientes.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/06-ciclo-de-vida.html#06-diagrama-6))

> **Laboratorio interactivo: Un teléfono simulado: mándalo al fondo, gíralo o deja que el sistema lo cierre**
>
> Elige la plataforma y dónde vive el carrito de Renata: solo en la vista, en el `ViewModel`, en el estado guardado o en el disco. Después haz que le entre una llamada, mándalo al fondo, gíralo, deja que el sistema necesite memoria o ciérralo desde las recientes, y vuelve a la app. Mira cada estado, los callbacks que recibe (o que no recibe) y si el carrito de 90,80 USD sobrevive. Simulado, con los estados y callbacks de la documentación de Apple y de Android.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-moviles/06-ciclo-de-vida.html#06-lab-1

### Práctica (en la terminal): Mira el ciclo de vida de la página en la Consola

Vas a correr la página del capítulo, que anota cada evento del ciclo de vida. Necesitas Node 22.18 o más nuevo; no hay `npm install`. Si ya tienes `tienda-movil`, entra a la carpeta y empieza por `npm run api`.

```
# Windows (PowerShell)
curl.exe -L -o tienda-movil.zip https://aaramirez.github.io/aplicaciones-moviles/tienda-movil.zip
tar -xf tienda-movil.zip
cd tienda-movil
npm run api

# macOS y Linux
curl -L -o tienda-movil.zip https://aaramirez.github.io/aplicaciones-moviles/tienda-movil.zip
unzip tienda-movil.zip
cd tienda-movil
npm run api
```

Deja esa terminal abierta. En otra, desde `tienda-movil`, escribe `npm run servir -- cap06_ciclo_de_vida` y abre `http://localhost:5173` en Chrome.

1. Abre las herramientas de desarrollador (F12), la pestaña **Consola** (*Console*), y activa la **barra de dispositivos** (*Device Toolbar*, Ctrl+Mayús+M o Cmd+Mayús+M) con un teléfono de la lista.
2. Cambia a otra pestaña, espera unos segundos y vuelve. Minimiza la ventana y vuelve.
3. En la barra de dispositivos, toca el botón de girar. Recarga la página.

**Qué observar:** al irte, la Consola anota `[ciclo] … blur → pasiva` y `[ciclo] … visibilitychange → oculta · hidden · carrito guardado en sessionStorage`; al volver, `visibilitychange → pasiva` y `focus → activa`. El registro de la página agrega el par en el teléfono (`STOPPED`, `RESUMED`). Al girar aparece `cambio de orientación … la página no se recrea y el carrito sigue igual`. Al recargar, `pageshow → activa · carga normal`. Si Chrome congela la pestaña oculta, verás también `freeze` y `resume`; no ocurre siempre.

## Guardar y restaurar el estado cuando el sistema cierra la app

Que el sistema cierre la app no es un error: es el trato. El error es que Renata lo note. Al volver, debe encontrar la pantalla como la dejó.

Hay cuatro lugares donde puede vivir un dato, y cada uno sobrevive a cosas distintas:

1. **Solo en la vista**: una variable de la pantalla, `remember` en Compose, `@State` en SwiftUI. Muere con la pantalla.
2. **En un objeto que vive con el proceso**: el **`ViewModel`** de Android o un objeto `@Observable` que la app mantiene. Sobrevive a que la pantalla se recree, pero no a la muerte del proceso.
3. **En el estado guardado** (*saved instance state*): un pequeño paquete de pares clave y valor que el sistema conserva **fuera** del proceso y le devuelve a la app cuando la vuelve a crear.
4. **En el disco**: archivos, preferencias y bases locales (el [capítulo 7](https://aaramirez.github.io/aplicaciones-moviles/07-datos-sin-conexion.html) es entero sobre esto). Sobrevive a todo.

El estado guardado es la maleta hecha de la analogía. En Android, por omisión guarda cosas como el texto de un campo o la posición del desplazamiento; se escribe en `onSaveInstanceState` y vuelve como el `Bundle` de `onCreate(savedInstanceState)`, que es `null` la primera vez. Con Compose se usa **`rememberSaveable`** para el estado de la vista y **`SavedStateHandle`** para el del `ViewModel`. La guía pone el límite: solo para una cantidad trivial de datos, porque se serializa en el hilo principal y ocupa memoria del sistema.

```
// El ViewModel sobrevive al giro; SavedStateHandle, a la muerte del proceso.
class CarritoViewModel(private val guardado: SavedStateHandle) : ViewModel() {
    val productos = guardado.getStateFlow("carrito", emptyList<Int>())
    fun agregar(productoId: Int) { guardado["carrito"] = productos.value + productoId }
}
```

La documentación de `SavedStateHandle` agrega un matiz: el estado guardado **está atado a la pila de tareas**. Si la persona cierra la app desde las recientes o reinicia el teléfono, desaparece: solo vuelve cuando el que cerró fue el sistema. Un carrito que Renata espera encontrar mañana va en el disco. En iOS, SwiftUI ofrece **`@SceneStorage`**, que guarda valores simples por escena y los devuelve cuando el sistema restaura la escena.

El proyecto trae el caso en Kotlin puro: `EstadoGuardado.kt` simula un `ViewModel`, una pantalla con una nota para el repartidor y un mapa que hace de estado guardado. Compilado con `kotlinc` 2.5.0, imprime:

```
Antes:          2 productos, nota='Dejar en portería'
Tras girar:     2 productos, nota=''
Tras la muerte: 2 productos, nota=''
```

El carrito sobrevive al giro (el `ViewModel` es el mismo objeto) y a la muerte del proceso (el nuevo `ViewModel` lo lee del mapa). La nota vivía solo en la pantalla y se pierde; con `rememberSaveable` volvería.

*Diagrama: **Qué sobrevive a qué.** Una tabla con cuatro filas, una por lugar donde puede vivir el dato (solo en la vista, en el `ViewModel` u objeto observable, en el estado guardado, en el disco), y cuatro columnas (girar la pantalla, al fondo y volver, muerte del proceso, la persona la cierra). Las celdas verdes dicen «sobrevive» y las naranjas «se pierde». La vista se pierde al girar solo en Android. El `ViewModel` no sobrevive a la muerte del proceso. El estado guardado sobrevive a todo menos a que la persona cierre la app. El disco sobrevive a todo. Al pie, el par en la web: el descarte de una pestaña es la muerte del proceso y `sessionStorage` vuelve con ella.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/06-ciclo-de-vida.html#06-diagrama-2))

En la página del capítulo, el carrito va en **`sessionStorage`**, que se parece mucho al estado guardado: es por pestaña, sobrevive a recargar y a que el navegador descarte la pestaña, y desaparece cuando la persona la cierra. La página lo escribe en cada cambio y al ocultarse, y al arrancar lo **valida**: un dato roto o de una versión vieja no debe tumbar la app. Las pruebas de `ciclo.test.mjs` lo cubren.

```
document.addEventListener("visibilitychange", () => {
  if (document.visibilityState === "hidden") {
    guardarCarrito(sessionStorage, carrito);  // el último momento seguro
  }
});
// al arrancar: versión distinta, JSON roto o producto inexistente → vacío
let carrito = leerCarrito(sessionStorage);
```

La clave de idempotencia del pedido ([Backend y APIs, capítulo 16](https://aaramirez.github.io/backend/16-idempotencia.html)) se guarda con el carrito: si la página muere justo después de «Comprar» y Renata lo toca otra vez, el reintento lleva la misma clave y no hay dos pedidos. Y `document.wasDiscarded` dice si el navegador había descartado la pestaña: enterarse, al volver, de que el proceso murió.

### Práctica (en el navegador): Guarda el carrito y recupéralo tras un descarte

Con la API y la página levantadas como en la práctica anterior, vas a mirar el estado guardado y a provocar el equivalente web de la muerte del proceso.

1. En `http://localhost:5173`, agrega la «Cafetera modelo A» y la «Olla modelo E». En las DevTools, abre el panel **Aplicación** (*Application*) > **Almacenamiento de sesión** (*Session storage*) > `http://localhost:5173` y busca la clave `tienda-carrito`.
2. Recarga la página. Después ciérrala, abre una pestaña nueva con la misma dirección y vuelve a mirar el panel.
3. Agrega de nuevo los dos productos y cambia a otra pestaña. En ella, abre `chrome://discards` (si Chrome dice que las páginas de depuración están inhabilitadas, actívalas en `chrome://chrome-urls` y vuelve), busca la fila de `localhost:5173` y toca «Urgent Discard». Vuelve a la pestaña de la tienda.

**Qué observar:** la clave `tienda-carrito` guarda `{"version":1,…,"lineas":[{"productoId":40,"cantidad":1},{"productoId":61,"cantidad":1}],"clave":null}` y la página muestra «Total: 90,80 USD». Al recargar aparece «Recuperamos tu carrito del almacenamiento de la sesión: 2 producto(s)». En la pestaña nueva, el almacenamiento de sesión está vacío: cerrar la pestaña es cerrar la app. Tras el descarte, la pestaña se recarga sola al volver, el registro anota `document.wasDiscarded = true` y el carrito sigue ahí, como el estado guardado que el sistema devuelve después de matar el proceso. `chrome://discards` es una herramienta interna de Chrome y puede cambiar entre versiones.

## Cambios de configuración: girar la pantalla y cambiar el idioma

Un **cambio de configuración** (*configuration change*) es un cambio en el entorno que puede pedir recursos distintos: la orientación, el idioma, el tamaño de la letra, el modo oscuro. En Android, por omisión, el sistema **destruye la Activity** y crea una nueva con la configuración nueva, para que cargue los textos del idioma correcto o el diseño horizontal. Es la flecha `onDestroy()` → `onCreate()` de la figura 1, y por eso el `ViewModel` existe: la Activity nueva recibe el mismo `ViewModel` que tenía la vieja, y el carrito pasa intacto. Lo que vivía solo en la vista, se pierde, salvo que vaya en `rememberSaveable`.

Se puede declarar en el manifiesto `android:configChanges` para que la Activity no se recree y Compose solo vuelva a dibujar con la configuración nueva; en una app hecha solo con Compose, la guía actual lo recomienda por rendimiento y para que las animaciones no se corten. Pero la misma guía advierte que no se use como atajo para no perder estado: es imposible desactivar del todo la recreación, y el estado igual se pierde con otro cambio de configuración, con la muerte del proceso o al cerrar la app. Diseñar para la muerte del proceso cubre los cambios de configuración gratis; al revés, no.

En iOS no hay recreación por girar: SwiftUI vuelve a calcular la misma vista con el nuevo tamaño, y las **clases de tamaño** (*size classes*), compacta o regular, dicen si conviene una columna o dos. Con el idioma, los foros de desarrolladores de Apple reportan que el sistema termina la app y la abre de nuevo; la documentación no lo detalla, pero a una app preparada para que la cierren no le hace falta nada especial.

En la web, girar cambia las medidas y dispara los *media queries* (`matchMedia` avisa), pero la página sigue siendo la misma. Por eso, en la primera práctica, el carrito siguió igual al girar.

## Permisos en tiempo de ejecución: pedir en contexto y aceptar el «no»

Una app vive en una **caja de arena** (*sandbox*): no puede ver los contactos, la ubicación, la cámara ni mostrar notificaciones sin permiso. Algunos se conceden al instalar, como usar la red. Los demás son **permisos en tiempo de ejecución** (*runtime permissions*): la app los pide mientras se usa, y el sistema muestra un diálogo que la app no puede cambiar. En Android son los permisos «peligrosos» y se piden así desde Android 6.0 (nivel de API 23). En iOS, además, cada permiso exige en el `Info.plist` una frase que explica para qué se usa (la de la cámara se llama `NSCameraUsageDescription`), y esa frase aparece en el diálogo.

Las notificaciones son el permiso que más apps piden mal. Desde **Android 13 (nivel de API 33)** existe el permiso **`POST_NOTIFICATIONS`**, y la documentación es explícita: en un dispositivo con Android 13 o más nuevo, las notificaciones de una app recién instalada están **apagadas por omisión** hasta que la persona concede el permiso. Si la app apunta a Android 13, ella decide cuándo aparece el diálogo; si no, el sistema lo muestra solo, normalmente al arrancar. En iOS, la app llama a `requestAuthorization(options:)`: la primera vez el sistema pregunta y anota la respuesta, y las siguientes llamadas **ya no preguntan**. iOS ofrece además la **autorización provisional** (*provisional authorization*), con la que los avisos llegan en silencio al centro de notificaciones y es la persona la que decide, al verlos, si los conserva.

Las dos plataformas recomiendan **pedir en contexto** (*in context*). La guía de Android da como buen momento «el usuario envía un pedido de comida a domicilio»; la de Apple, después de que la persona programa su primera tarea, y no al abrir la app. Para Tienda Ejemplo: **justo después de comprar**.

*Diagrama: **Pedir el permiso en contexto y aceptar el «no».** Renata compra el pedido 60234 (90,80 USD). La app muestra su propia tarjeta: «¿Te avisamos cuando tu pedido salga?», con «Sí, avísame» y «Ahora no». Por «Ahora no», la app no llama al sistema y puede volver a ofrecer más adelante. Por «Sí, avísame», el diálogo del sistema (`requestAuthorization` en iOS, `POST_NOTIFICATIONS` desde Android 13, `requestPermission()` en la web), siempre dentro del toque de la persona. «Permitir» lleva, en verde, a las notificaciones; «No permitir», en naranja, a una app que sigue igual: avisos dentro de la app, sin insistir, con la opción de cambiarlo en los ajustes. Abajo, en gris, lo que no se hace: el diálogo del sistema al abrir la app por primera vez.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/06-ciclo-de-vida.html#06-diagrama-3))

La tarjeta propia no es un adorno. El diálogo del sistema es caro: en iOS se muestra una sola vez, y en Android, si la persona toca «No permitir» más de una vez, el sistema lo toma como «no volver a preguntar». La tarjeta propia se puede rechazar sin gastar nada. Android tiene `shouldShowRequestPermissionRationale()`, que dice cuándo conviene explicar el porqué antes de pedir.

Después viene **aceptar el «no»**. La guía de Android lo enumera: perder lo menos posible, señalar dónde falta algo sin bloquear la interfaz y no presionar para que la persona cambie de opinión. Sin notificaciones, la app funciona entera: el estado se ve en «Mis pedidos». La página lo decide en una función que se prueba sola:

```
// "granted" → avisar · "denied" → avisos dentro de la app
// "default" → ofrecer la tarjeta, salvo un «ahora no» de hace menos
// de 30 días (decisión de la tienda, no de la plataforma)
decidirAviso("default", { respuesta: "ahora-no", en: haceUnaSemana });
// → "respetar-no"
```

En la web, `Notification.requestPermission()` devuelve `"granted"`, `"denied"` o `"default"` (cerró sin elegir). Solo existe en contextos seguros y, según MDN, debe llamarse en respuesta a una acción de la persona. Un `"denied"` solo lo cambia la persona, desde la configuración del sitio.

### Práctica (en el navegador): Pide el permiso en contexto, recibe un push y revócalo

Con la API y la página levantadas, vas a recorrer el permiso como Renata y a mandar un *push* al Service Worker desde las DevTools. Usa una ventana normal de Chrome, no de incógnito.

1. En `http://localhost:5173`, agrega los dos productos y toca «Comprar». Cuando aparezca la tarjeta, toca «Ahora no». Recarga, agrega un producto, compra otra vez y mira si la tarjeta vuelve.
2. En las DevTools, Aplicación > Almacenamiento local (*Local storage*), borra la clave `tienda-avisos`. Compra otra vez, toca «Sí, avísame» y permite las notificaciones. Toca «Simular el aviso del envío del pedido 59521» y después toca la notificación.
3. En Aplicación > **Service Workers**, escribe en el campo junto al botón «Push» el texto `{"titulo":"Tu pedido 60234 salió","cuerpo":"Va en camino.","url":"/pedidos/60234"}` y toca «Push».
4. Toca el ícono a la izquierda de la dirección > **Configuración del sitio** > Notificaciones > «Bloquear». Recarga y toca otra vez el botón de simular.

**Qué observar:** la primera compra crea el pedido 60234 y la tarjeta aparece; «Ahora no» no muestra ningún diálogo del navegador, y en la compra siguiente (60235) la tarjeta no vuelve: la página respeta el «no» durante 30 días. Con el permiso concedido, la línea «Permiso del navegador» dice `concedido (granted)`, aparece la notificación «Tu pedido 59521 salió» y al tocarla la pestaña pasa a `/pedidos/59521` con «Se abrió desde: el toque en la notificación». El botón «Push» muestra «Tu pedido 60234 salió», sin pasar por ningún servicio de *push*. Con el permiso bloqueado, la línea dice `negado (denied)`, la tarjeta ya no se ofrece y el botón muestra el aviso dentro de la página.

## Trabajo en segundo plano y sus límites

Esteban quiere que la app revise cada tanto si los pedidos de Renata cambiaron. En un teléfono, un temporizador muere con la suspensión, y con razón: cien apps despertándose cuando quieren vacían la batería. Las plataformas ofrecen trabajo en segundo plano, pero **el sistema decide cuándo corre**.

En Android, la herramienta recomendada para el trabajo que debe terminar aunque la app se cierre es **WorkManager**, de Jetpack. Se le describe el trabajo, las **condiciones** (*constraints*) que deben cumplirse (con red, con red sin medir como el Wi-Fi, con batería que no esté baja, cargando, con el teléfono inactivo, con espacio suficiente) y, si se repite, el intervalo. La documentación fija un límite concreto: **el intervalo mínimo de un trabajo periódico es de 15 minutos**, el mismo de `JobScheduler`, y el momento exacto depende de las condiciones y de las optimizaciones del sistema. Para lo urgente que la persona inició, como enviar un pago, existe el **trabajo acelerado** (*expedited work*), que corre de inmediato pero contra una **cuota** de tiempo de ejecución que depende del grupo de espera de la app (*standby bucket*). Lo que la persona ve mientras ocurre, como una navegación, va en un **servicio en primer plano** (*foreground service*), con una notificación visible.

```
val condiciones = Constraints.Builder().setRequiredNetworkType(NetworkType.CONNECTED).build()
val revisar = PeriodicWorkRequestBuilder<RevisarPedidosWorker>(1, TimeUnit.HOURS)
    .setConstraints(condiciones)       // «cada hora, como mínimo, y solo con red»
    .build()
```

En iOS, el marco **BackgroundTasks** ofrece dos clases de tareas que se registran con **`BGTaskScheduler`**: **`BGAppRefreshTask`**, para actualizaciones cortas que esperan un resultado rápido, y **`BGProcessingTask`**, para trabajos largos, que según la documentación solo corren con el dispositivo inactivo y se cortan cuando la persona vuelve a usarlo. La app las solicita y el sistema la despierta cuando le parece; SwiftUI las recibe con el modificador `.backgroundTask(.appRefresh("com.ejemplo.tienda.actualizar"))`. Para terminar algo que ya empezó (escribir un archivo justo cuando la persona sale), está `beginBackgroundTask`, que pide tiempo extra. La documentación no promete una cantidad: dice que es un tiempo **finito**, que se puede consultar en `backgroundTimeRemaining` y que, si la app no avisa que terminó antes de que se acabe, el sistema la mata.

La consecuencia de diseño es la que importa: **ninguna de estas herramientas sirve para avisar a tiempo**. Si Renata tiene que enterarse a las 11:05 de que su pedido salió, ni WorkManager ni `BGAppRefreshTask` lo garantizan. Eso lo resuelve el servidor con una notificación *push*, la sección que sigue.

La web es más estricta: una pestaña oculta corre sus temporizadores con menos frecuencia y una congelada no corre nada. La Background Sync API, en el Service Worker, reintenta un envío cuando vuelve la red, pero solo existe en los navegadores basados en Chromium. El Service Worker es tema del [capítulo 5](https://aaramirez.github.io/aplicaciones-moviles/05-hibridas-y-pwa.html).

## Notificaciones locales y *push*: APNs y FCM

Hay dos clases de notificaciones. La **notificación local** (*local notification*) la programa la propia app en el teléfono: «recuérdame mañana a las 9». La **notificación remota** o ***push*** la manda un servidor cuando ocurre algo que el teléfono no puede saber, como que el pedido 59521 salió de la bodega. La app no puede mantener una conexión abierta con el servidor (el sistema la suspendería), así que cada plataforma tiene un servicio intermedio que el sistema mantiene conectado por todas las apps: **APNs** (*Apple Push Notification service*, el servicio de notificaciones push de Apple) y **FCM** (*Firebase Cloud Messaging*, la mensajería en la nube de Firebase, de Google).

El recorrido tiene dos partes. Primero, el **registro**: la app le pide al sistema un **token del dispositivo** (*device token*), un identificador que dice «esta app en este teléfono», y se lo manda al servidor de la tienda con la sesión de Renata. El token no depende del permiso: el permiso decide si el aviso se muestra, no si llega. Después, el **envío**: cuando el servicio de envíos publica el evento `envio.creado` del pedido 59521, el 15-10-2026 a las 11:05 (los eventos y su sobre son del [capítulo 20 de Backend y APIs](https://aaramirez.github.io/backend/20-mensajeria.html)), el servicio de notificaciones de la tienda busca los tokens de Renata y llama a APNs o a FCM, que lo entregan al teléfono.

*Diagrama: **El recorrido de un *push* por APNs y FCM.** Cuatro participantes: la app de la tienda, el sistema del teléfono, APNs o FCM, y el servidor de la tienda. Arriba, el registro: ① la app pide registrarse; ② el sistema obtiene el token del dispositivo y se lo da a la app; ③ la app lo manda al servidor con la sesión de Renata. Una línea punteada marca el 15-10-2026 a las 11:05 y el evento `envio.creado` del 59521. ④ El servidor manda a APNs o FCM el token, «Tu pedido 59521 salió» y la ruta; ⑤ APNs o FCM lo entrega, o lo guarda si el teléfono no tiene red; ⑥ el sistema muestra el aviso aunque la app esté cerrada; ⑦ Renata lo toca y se abre `/pedidos/59521`; ⑧ la app pide `GET /api/v1/pedidos/59521` y recibe el detalle. Al pie: FCM entrega a los iPhone por APNs, y el aviso no lleva los datos del pedido.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/06-ciclo-de-vida.html#06-diagrama-4))

APNs se usa por **HTTP/2** con TLS 1.2 o más nuevo, autenticándose con un token o un certificado de la cuenta de desarrollador de Apple, y su documentación fija el tamaño: el cuerpo JSON de una notificación **no puede pasar de 4 KB** (4096 bytes). FCM se usa con su API **HTTP v1** y una cuenta de servicio del proyecto de Firebase; según su documentación de arquitectura, FCM no entrega por sí solo: pasa el mensaje a la capa de transporte de cada plataforma, que es la de Android para los teléfonos Android, **APNs para los dispositivos de Apple** y el protocolo Web Push para los navegadores. Por eso usar FCM en las dos plataformas igual exige configurar APNs.

```
POST https://api.push.apple.com/3/device/<token del iPhone de Renata>
apns-push-type: alert
apns-topic: com.ejemplo.tienda

{"aps": {"alert": {"title": "Tu pedido 59521 salió", "body": "Va en camino a Quito."}},
 "url": "https://www.tienda.ejemplo.com/pedidos/59521"}
```

El mensaje **no** lleva el total, la dirección ni los productos: lleva el aviso y adónde ir, porque queda visible en la pantalla bloqueada y viaja por los servidores de Apple o de Google. Lo que pasa depende del estado de la app: si está en primer plano, iOS no muestra el banner por omisión y le pasa el aviso a la app, que decide; en Android, un mensaje con notificación tampoco se muestra solo y llega al código de la app. Si está en el fondo o cerrada, lo muestra el sistema sin despertarla.

> **Laboratorio interactivo: El recorrido de «Tu pedido 59521 salió», del servidor a la pantalla**
>
> Elige un iPhone (APNs) o un Android (FCM), si el permiso está concedido o negado, si la app está en primer plano, en el fondo o cerrada, y si el teléfono está en modo avión hasta las 11:20. Avanza paso a paso: el registro del token, el evento `envio.creado`, la llamada del servidor con su JSON, la entrega, lo que muestra la pantalla, el toque con el enlace profundo y el detalle que se pide a la API. Todo es simulado: no hay cuentas de Apple ni de Google, y los tokens son de mentira.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-moviles/06-ciclo-de-vida.html#06-lab-2

La página del capítulo no hace *push* real: APNs y FCM exigen cuentas. Hace de verdad la mitad del teléfono. La notificación local la muestra el Service Worker con `showNotification()`, porque, según MDN, el constructor `new Notification()` lanza un error en casi todos los navegadores móviles. Y el Service Worker escucha el evento `push`, que el botón «Push» de las DevTools dispara directamente, sin servicio intermedio:

```
self.addEventListener("push", (e) => {
  const { titulo, opciones } = notificacionDesdePush(e.data ? e.data.text() : "");
  e.waitUntil(self.registration.showNotification(titulo, opciones));
});
```

Cada notificación lleva una etiqueta (`tag: "envio-59521"`): si llega otro aviso del mismo pedido, reemplaza al anterior en lugar de apilarse. Android agrega los **canales de notificación** (*notification channels*): la persona apaga «promociones» sin apagar «estado de mis pedidos».

## Enlaces profundos (*deep links*)

Un **enlace profundo** (*deep link*) es una dirección que abre una pantalla concreta de la app en lugar de su inicio: el detalle del pedido 59521, no el catálogo. Sirve para las notificaciones, un correo o un mensaje reenviado. Hay tres formas, y la diferencia está en quién garantiza que el enlace es de la tienda.

La más vieja es el **esquema propio** (*custom URL scheme*): `tiendaejemplo://pedidos/59521`. Funciona en las dos plataformas, pero nadie lo verifica: otra app puede declarar el mismo esquema, y si la app no está instalada el enlace no lleva a ninguna parte.

La forma recomendada usa una dirección web, `https://www.tienda.ejemplo.com/pedidos/59521`, y una **asociación verificada** entre la app y el dominio. En iOS se llaman **enlaces universales** (*universal links*): el sitio publica un archivo `apple-app-site-association` en su carpeta `.well-known`, por HTTPS con un certificado válido y sin redirecciones, y la app declara el dominio en sus capacidades. En Android son los **App Links**, disponibles desde Android 6 en dispositivos con los servicios de Google: el sitio publica `/.well-known/assetlinks.json` y el `intent-filter` de la app lleva `android:autoVerify="true"`. Una vez verificados, el enlace abre la app sin preguntar; si la app no está instalada, abre la misma dirección en el navegador, donde la web de la tienda muestra el pedido.

*Diagrama: **Tres clases de enlace profundo al pedido 59521.** Arriba, el esquema propio `tiendaejemplo://pedidos/59521`: nadie lo verifica, otra app puede quedarse con él y, sin la app, no lleva a ninguna parte. En el medio y abajo, el enlace universal de iOS y el App Link de Android, con la misma dirección `https://www.tienda.ejemplo.com/pedidos/59521`. Los dos se verifican con archivos que el sitio publica en `/.well-known/` (`apple-app-site-association` y `assetlinks.json`) y con el dominio declarado en la app `com.ejemplo.tienda`. Con la app instalada abren el detalle sin preguntar; sin ella, la misma página en el navegador. Abajo, la regla: validar la ruta, pedir el detalle a la API y nunca ejecutar una acción desde un enlace.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/06-ciclo-de-vida.html#06-diagrama-5))

El camino del enlace depende del estado de la app. En SwiftUI, `onOpenURL` lo recibe siempre. En UIKit, según la documentación de Apple, si la app no estaba corriendo el enlace universal llega a `scene(_:willConnectTo:options:)` después del arranque, y si estaba corriendo o suspendida, a `scene(_:continue:)`. En Android llega como el `Intent` que abre la Activity. La documentación de Apple advierte que un enlace universal es una posible puerta de ataque: hay que validar sus parámetros, descartar las direcciones mal formadas y no dejar que un enlace borre contenido o muestre información sensible.

```
// /pedidos/59521, /pedidos/59521/ o la URL completa → 59521; cualquier otra cosa → null
export function rutaDePedido(ruta) {
  let camino = String(ruta);
  try { camino = new URL(camino, "http://localhost").pathname; } catch { return null; }
  const m = /^\/pedidos\/(\d{1,9})\/?$/.exec(camino);
  return m ? Number(m[1]) : null;
}
```

En la página del capítulo, el enlace profundo es `http://localhost:5173/pedidos/59521`. El servidor local no tiene un archivo en esa ruta: el Service Worker hace de sistema operativo y entrega `index.html`, y la app lee la ruta, la valida y pide el detalle. Al tocar la notificación, el Service Worker enfoca la pestaña de la tienda o, si no hay, abre una en el detalle: el arranque en frío. Las pruebas comprueban que `/pedidos/59521/cancelar` o `/pedidos/abc` no abren nada.

> **En la práctica.** Las apps de comercio grandes resuelven estas piezas con servicios del mercado. Para el *push*, FCM en las dos plataformas o servicios como OneSignal, Braze o Airship, que agregan segmentos y medición encima de APNs y FCM. Para los enlaces, el servicio Firebase Dynamic Links, que muchas apps usaban, dejó de funcionar el 25 de agosto de 2025, y su lugar lo ocuparon los enlaces universales y los App Links propios o servicios como Branch. Ningún servicio decide por Esteban cuándo pedir el permiso ni qué hacer con el «no».

## Lo que te llevas

**Diseñar para que el sistema pueda cerrar la app en cualquier momento.** En iOS, en Android y en la web, desde el fondo el proceso puede morir sin aviso, así que lo importante se guarda al salir del primer plano. Cada dato vive donde corresponde: la vista para lo efímero, el `ViewModel` para sobrevivir al giro, el estado guardado (`SavedStateHandle`, `rememberSaveable`, `@SceneStorage`, `sessionStorage`) para volver tras la muerte del proceso, y el disco para lo que debe durar aunque la persona cierre la app. Un cambio de configuración en Android recrea la Activity, y quien ya diseñó para la muerte del proceso lo tiene resuelto. Los permisos se piden en contexto, con una tarjeta propia antes del diálogo del sistema, y el «no» se acepta sin bloquear nada. El trabajo en segundo plano lo programa el sistema (WorkManager, con un mínimo de 15 minutos entre repeticiones; `BGTaskScheduler`) y no sirve para avisar a tiempo: eso es un *push* por APNs o FCM, que lleva el aviso y la ruta, no los datos. Y el enlace profundo es una entrada desde fuera que se valida. El capítulo siguiente lleva el carrito y los pedidos al disco del teléfono y los sincroniza cuando vuelve la señal.

## Pruébate

### Pruébate

- **¿Por qué no conviene guardar el carrito en `onPause` ni esperar a `onDestroy`?**
  Respuesta: `onPause` es muy breve y `onDestroy` no llega cuando el sistema mata el proceso. El lugar es `onStop` (o cada cambio), como `.background` en SwiftUI.
- **Un `ViewModel` guarda el carrito. ¿Sobrevive a girar la pantalla? ¿Y a que el sistema mate el proceso mientras la app está en el fondo?**
  Respuesta: Al giro sí: la Activity nueva recibe el mismo `ViewModel`. A la muerte del proceso no; para eso está `SavedStateHandle` o el disco.
- **Renata cierra la app desde las recientes y la abre al día siguiente. ¿Encuentra lo que estaba en `SavedStateHandle`?**
  Respuesta: No. El estado guardado está atado a la pila de tareas y se descarta cuando la persona cierra la app a propósito. Lo que deba durar va en el disco.
- **¿Por qué la app muestra su propia tarjeta «¿Te avisamos?» antes de llamar al diálogo del sistema?**
  Respuesta: Porque el diálogo del sistema es caro: en iOS aparece una sola vez y en Android dos negativas lo convierten en «no volver a preguntar». La tarjeta propia se puede rechazar sin perder nada.
- **¿Por qué WorkManager no sirve para avisar a Renata a las 11:05 que su pedido salió?**
  Respuesta: Porque el sistema decide cuándo corre el trabajo según las condiciones y sus optimizaciones, y un trabajo periódico no puede repetirse cada menos de 15 minutos. Un aviso puntual lo manda el servidor por *push*.
- **¿Qué gana un enlace universal o un App Link frente a `tiendaejemplo://pedidos/59521`?**
  Respuesta: La verificación: el dominio demuestra con un archivo en `/.well-known/` que la app es suya, así que otra app no puede quedarse con el enlace, y si la app no está instalada la misma dirección abre la web.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son el modo Doze y los grupos de espera de las apps (*App Standby Buckets*) de Android, y cómo cambian cuándo corre el trabajo en segundo plano?
   Pista: busca «Android Doze App Standby Buckets».
2. ¿Qué es una notificación silenciosa (*background notification*, `content-available`) en iOS y por qué Apple no garantiza que despierte a la app?
   Pista: busca «pushing background updates to your app».
3. ¿Qué son las claves VAPID y cómo autentica un servidor sus mensajes de Web Push ante el servicio del navegador?
   Pista: busca «[RFC 8292](https://www.rfc-editor.org/rfc/rfc8292) VAPID».
4. ¿Qué es la caché de atrás y adelante (*back/forward cache*) del navegador y por qué un manejador de `unload` puede impedir que una página entre en ella?
   Pista: busca «bfcache web.dev».
5. ¿Qué son los *Live Activities* de iOS y en qué se diferencian de una notificación para seguir un pedido en curso?
   Pista: busca «ActivityKit Live Activities».

## Para saber más

### Para saber más

- [The activity lifecycle](https://developer.android.com/guide/components/activities/activity-lifecycle) · los callbacks, la relación entre el estado y la muerte del proceso, y el estado guardado, en la guía de Android, en inglés
- [Saved State module for ViewModel](https://developer.android.com/topic/libraries/architecture/viewmodel/viewmodel-savedstate) · SavedStateHandle, qué guarda y cuándo se descarta, en inglés
- [Managing your app's life cycle](https://developer.apple.com/documentation/uikit/managing-your-app-s-life-cycle) · los estados de la escena en iOS, en la documentación de Apple, en inglés
- [Page Lifecycle API](https://developer.chrome.com/docs/web-platform/page-lifecycle-api) · los estados y eventos de una página, freeze, resume y document.wasDiscarded, en Chrome for Developers, en inglés
- [Notification runtime permission](https://developer.android.com/develop/ui/views/notifications/notification-permission) · POST_NOTIFICATIONS en Android 13 y cuándo pedirlo, en inglés
- [Asking permission to use notifications](https://developer.apple.com/documentation/usernotifications/asking-permission-to-use-notifications) · requestAuthorization, el pedido en contexto y la autorización provisional, en inglés
- [FCM architectural overview](https://firebase.google.com/docs/cloud-messaging/fcm-architecture) · cómo viaja un mensaje de FCM y por qué pasa por APNs en los dispositivos de Apple, en inglés

---

# Datos en el móvil: almacenamiento, offline-first y sincronización

*Renata arma su carrito en el bus, sin señal, y toca «Comprar» antes de bajarse. Una app que depende de la red le muestra un error y pierde la venta; una app offline-first guarda el pedido en el teléfono, lo envía cuando vuelve la señal y, si la respuesta se pierde en el camino, reintenta sin crear un segundo pedido. Este capítulo recorre dónde se guardan los datos en iOS, Android y la web, cómo se consume la API de pedidos con sus lineamientos, por qué la red móvil obliga a reintentar con una clave de idempotencia, cómo se construye un repositorio con la base local como fuente de verdad y una cola de cambios pendientes, qué hacer cuando el mismo carrito se editó sin red en el teléfono y en la tableta, y cómo llegan los datos en tiempo real y en segundo plano.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aplicaciones-moviles/07-datos-sin-conexion.html.

## Dónde guardar: preferencias, archivos y bases locales (SQLite, Room, Core Data)

Esteban Arango, el desarrollador móvil de Tienda Ejemplo, ya tiene la app que muestra el catálogo y arma el carrito de Renata Ortiz. Hasta ahora todo vive en memoria: si el sistema cierra la app para liberar recursos, como vio el [capítulo 6](https://aaramirez.github.io/aplicaciones-moviles/06-ciclo-de-vida.html), el carrito desaparece. Y si Renata abre la app en el bus, sin señal, la pantalla queda vacía porque el catálogo se pide a la API cada vez. Lo primero es decidir qué se guarda en el teléfono y dónde.

> **Imagínalo así.** Piensa en una cocina. Las preferencias son las notas pegadas en la nevera: pocas, cortas y a la vista («sin azúcar», «tema oscuro»). Los archivos son la alacena: cajas cerradas que se sacan enteras, como una foto o un PDF. La base de datos es la despensa ordenada con etiquetas: muchos frascos que se buscan, se cuentan y se combinan. Nadie guarda la harina en una nota de la nevera, ni pega cada grano de arroz con su etiqueta.

Un teléfono ofrece tres lugares, y cada plataforma les pone su nombre:

- **Preferencias** (*preferences*): pares de clave y valor pequeños, como el idioma, el tema o si ya se mostró la bienvenida. En iOS es **UserDefaults**; en Android, **SharedPreferences** y su reemplazo, **DataStore**, que la documentación de Android recomienda a quien todavía usa SharedPreferences porque escribe de forma asíncrona y transaccional; en la web, `localStorage`, que es síncrono y solo guarda texto. Las preferencias no son para datos de la persona ni para secretos: un token va al llavero del sistema (Keychain y Keystore), que es tema del [capítulo 9](https://aaramirez.github.io/aplicaciones-moviles/09-seguridad-movil.html).
- **Archivos** (*files*): fotos, documentos y respuestas grandes. Cada app tiene su carpeta privada (su *sandbox*, el espacio aislado que el sistema le asigna) y una carpeta de caché que el sistema puede vaciar cuando falta espacio.
- **Una base de datos local** (*local database*): muchos registros con relaciones, que se consultan, se filtran y se cambian de a poco. Aquí van el catálogo, el carrito, los pedidos y la cola de cambios pendientes de este capítulo.

La base local de casi todo teléfono es **SQLite**, una base de datos SQL que vive dentro de la app como una biblioteca, sin servidor aparte, en un solo archivo. Su sitio la describe como la base de datos más desplegada del mundo, y viene incluida en iOS y en Android. Pocas veces se usa a pelo: cada plataforma pone encima una capa que convierte filas en objetos.

- **Room**, de Android Jetpack, define cada tabla como una clase de Kotlin con `@Entity`, cada consulta como una función de una interfaz `@Dao` con su SQL, revisado al compilar, y puede devolver un `Flow` que emite una lista nueva cada vez que la tabla cambia.
- **Core Data** es el marco de Apple para guardar un grafo de objetos, disponible desde iOS 3.0 y con SQLite por debajo por omisión. **SwiftData**, desde iOS 17, hace lo mismo con la macro `@Model` sobre una clase de Swift y `@Query` en la vista de SwiftUI.
- En **Flutter** se usan paquetes como sqflite o drift; en **React Native**, bibliotecas sobre SQLite; en la web, **IndexedDB**, una base de objetos asíncrona que trae el navegador.

*Diagrama: **Dónde guarda cada plataforma.** Una tabla de cuatro filas (preferencias, archivos, base local y secretos) por cuatro columnas (iOS, Android, Flutter y la web). Preferencias: UserDefaults, DataStore o SharedPreferences, shared_preferences, `localStorage`. Archivos: la carpeta de la app con FileManager, la carpeta de la app con File, path_provider, Cache Storage. Base local: Core Data o SwiftData sobre SQLite, Room sobre SQLite, sqflite o drift, IndexedDB. Secretos, en gris y con un candado: Keychain, Keystore, flutter_secure_storage y «ninguno seguro» en la web, con la nota «capítulo 9». A la derecha, para cada fila, qué se guarda: el tema, una foto, el carrito y la cola, un token.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/07-datos-sin-conexion.html#07-diagrama-1))

El proyecto del curso trae los tres sabores para leer, con el mismo modelo: el carrito, los productos y la cola. Así se ve la parte de Room que guarda la cola (el archivo completo, con WorkManager, está en `cap07_datos_sin_conexion/fragmentos/TiendaDb.kt`):

```
@Entity(tableName = "cambio_pendiente",
        indices = [Index(value = ["idempotencyKey"], unique = true)])
data class CambioPendiente(
    @PrimaryKey(autoGenerate = true) val orden: Long = 0,
    val idempotencyKey: String,   // se fija al encolar
    val cuerpoJson: String,
)

@Dao
abstract class CarritoDao {
    @Query("SELECT * FROM linea_carrito ORDER BY productoId")
    abstract fun observarCarrito(): Flow<List<LineaCarrito>>

    @Transaction  // encolar y vaciar el carrito: todo o nada
    open suspend fun comprar(cuerpoJson: String) { /* … */ }
}
```

Y la de SwiftData, en `fragmentos/Carrito.swift`:

```
@Model
final class CambioPendiente {
    @Attribute(.unique) var idempotencyKey: String
    var cuerpoJSON: Data
    var creadoEn: Date
}

struct CarritoView: View {
    @Query(sort: \LineaCarrito.productoId) private var lineas: [LineaCarrito]
    // …
}
```

Un detalle que se repite en las tres versiones: los precios se guardan en **centavos**, como enteros. 22,90 más 67,90 en números de coma flotante puede no dar exactamente 90,80; 2290 más 6790 siempre da 9080. El fragmento `esquema.sql` lo comprueba con el SQLite que trae Python, y los [lineamientos de referencia](https://aaramirez.github.io/backend/14-lineamientos.html) explican por qué la API manda los montos como texto.

## Consumir APIs con los lineamientos de referencia: el sobre de respuesta, los errores con `traceId` y la paginación (el diseño de la API está en Backend y APIs)

La app de Esteban consume la misma API de pedidos que Diego Paz construyó en [Backend y APIs](https://aaramirez.github.io/backend/14-lineamientos.html) y que Olga Montoya usa en el panel de [Frontend](https://aaramirez.github.io/frontend/05-consumir-apis.html). Los lineamientos de referencia fijan tres cosas que el cliente móvil lee igual que el web: el éxito llega en un **sobre** (*envelope*) `{"data": …}`, con `meta` al lado cuando es una lista; el error llega como `{"error": {"codigo", "mensaje", "detalles"}, "traceId"}`; y las listas se paginan con un **cursor** (*cursor pagination*) que el cliente devuelve tal cual.

Cómo se diseña cada pieza y por qué es así está en Backend y APIs. Cómo se construye un cliente único que abre el sobre y traduce cada código de estado está en el capítulo 5 de Frontend. Aquí importa lo que cambia en el teléfono, que son tres cosas.

**El cliente es el mismo, y es pequeño.** El proyecto trae `comun/api.js`, un cliente que abre el sobre y convierte cada error en un `ErrorDeApi` con su `codigo`, su `mensaje` y su `traceId`. En Android se suele hacer con Retrofit u OkHttp y kotlinx.serialization; en iOS, con `URLSession` y `Codable`; en Flutter, con los paquetes http o dio. La forma es la misma: un punto de entrada configurado una vez, y ninguna pantalla que arme peticiones a mano.

**La página no se vuelve a pedir: se guarda.** En la web, una lista paginada vive mientras la pestaña está abierta. En el teléfono, las páginas que ya llegaron se escriben en la base local, y la pantalla lee de ahí. Si Renata baja hasta su pedido 59521 con señal y después entra al metro, la lista sigue completa; lo que falta es solo la página siguiente, y la pantalla lo dice con un «Sin conexión: mostrando lo guardado».

**El `traceId` se guarda junto al error.** En la web, el error se ve en el momento. En el móvil, un pedido puede fallar en segundo plano, a las tres de la mañana, cuando la cola se vacía sola. Si la API responde `422 pedido-invalido` porque un producto ya no existe, la app guarda el pedido como rechazado con su código y su `traceId`, y se lo muestra a Renata la próxima vez que abra «Mis pedidos». Así, cuando llame a soporte, el código que dicta lleva a Diego a la línea exacta del registro.

## Red móvil: latencia, cortes y reintentos con clave de idempotencia

En la oficina, una petición a la API va y vuelve en unos milisegundos y casi nunca falla. En un teléfono, la misma petición puede tardar segundos, quedar a medias al pasar de wifi a datos móviles, o perderse al entrar a un túnel. Por qué la latencia de la red celular sube y la señal se pierde es tema de [«Cómo funciona un telco»](https://aaramirez.github.io/telco/24-la-red-movil.html); para la app basta una consecuencia: **cualquier petición puede quedarse sin respuesta, y el cliente no sabe si llegó**.

> **Imagínalo así.** Mandas un giro por una ventanilla y, justo cuando el cajero va a darte el recibo, se corta la luz. ¿Salió el dinero o no? Si vuelves a mandarlo «por si acaso», tal vez lo pagas dos veces. Si no lo mandas, tal vez no llega. La salida es que el giro lleve un número que tú elegiste antes de ir: si la oficina ya tiene un giro con ese número, te da el recibo del primero en lugar de cobrarte otro.

Para un `GET` da igual: pedir el catálogo dos veces no cambia nada. Para `POST /api/v1/pedidos` es la diferencia entre un pedido y dos. La solución, del lado del servidor, es la del [capítulo 16 de Backend y APIs](https://aaramirez.github.io/backend/16-idempotencia.html): una **clave de idempotencia** (*idempotency key*) que el cliente genera **una vez por intención**, la manda en la cabecera `Idempotency-Key`, y el servidor guarda la respuesta de la primera petición con esa clave y se la devuelve a las repeticiones con `Idempotent-Replayed: true`, sin crear nada nuevo.

En el móvil, la regla «una clave por intención» tiene una exigencia más: **la clave se guarda en la base local junto con el pedido**. Si el sistema cierra la app entre el primer intento y el segundo, o Renata apaga el teléfono, el reintento de mañana manda la misma clave. Una clave que vive en una variable en memoria se pierde con la app, y el reintento siguiente crearía otro pedido.

*Diagrama: **El pedido 60234 de Renata: una respuesta perdida y un reintento con la misma clave.** Tres participantes: la app, la red móvil y la API de pedidos. ① Renata toca «Comprar» sin señal: la app guarda el pedido «por enviar» y su clave en la base local. ② Vuelve la señal: la app manda `POST /api/v1/pedidos` con `Idempotency-Key`. ③ La API crea el 60234 y guarda la respuesta con la clave. ④ La respuesta se pierde en la red (cruz naranja): la app ve «sin respuesta». ⑤ La app espera 250 ms y reintenta con la misma clave, que leyó de la base. ⑥ La API devuelve el `201` guardado con `Idempotent-Replayed: true`. A la derecha, la cuenta: un toque, dos peticiones, un pedido. Abajo, en gris, una clave nueva por intento: dos pedidos, 60234 y 60235.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/07-datos-sin-conexion.html#07-diagrama-2))

El sincronizador del proyecto, en `sincronizador.mjs`, sigue las reglas de los reintentos seguros:

1. **Solo se reintenta lo que puede cambiar**: sin respuesta, `408`, `429`, `502`, `503` y `504`. Un `422` dará lo mismo siempre: el pedido queda rechazado y se le dice a Renata.
2. **Se espera cada vez más, con azar.** Es la **espera exponencial con variación aleatoria completa** (*exponential backoff with full jitter*): el máximo se duplica (0,5 s, 1 s, 2 s, 4 s, hasta un tope de 8 s) y la espera real se elige al azar entre cero y ese máximo. Así, mil teléfonos que pierden la señal juntos al entrar al mismo túnel no vuelven todos en el mismo milisegundo.
3. **Hay un límite por ronda**: cinco intentos. Después, el cambio se queda en la cola con su clave, y la próxima ronda empieza cuando vuelva la red.

```
for (let intento = 0; ; intento++) {
  try {
    // la MISMA clave en cada intento: viene de la cola, no se genera aquí
    const r = await cliente.crearPedido(cambio.cuerpo, cambio.clave);
    const repetida = r.cabeceras.get("Idempotent-Replayed") === "true";
    // … el pedido local pasa de «por-enviar» al 60234 «creado»
    return { ok: true, pedidoId: r.data.pedidoId, repetida };
  } catch (e) {
    if (!esReintentable(e) || intento + 1 >= maxIntentos) { /* … */ }
    await esperar(esperaExponencial(intento, { base, tope, azar }));
  }
}
```

### Práctica (en la terminal): Pierde una respuesta y reintenta con la misma clave

Vas a levantar la API con `PERDER=100`, que crea el pedido y corta la conexión sin responder en la primera ejecución de cada `POST` con clave, y a ver qué pasa con `curl` y con el sincronizador del capítulo. Necesitas Node 22.18 o más nuevo; el proyecto no lleva `npm install`. En una terminal:

```
# Windows (PowerShell)
curl.exe -L -o tienda-movil.zip https://aaramirez.github.io/aplicaciones-moviles/tienda-movil.zip
tar -xf tienda-movil.zip
cd tienda-movil
$env:PERDER="100"
npm run api

# macOS y Linux
curl -L -o tienda-movil.zip https://aaramirez.github.io/aplicaciones-moviles/tienda-movil.zip
unzip tienda-movil.zip
cd tienda-movil
PERDER=100 npm run api
```

En otra terminal, desde `tienda-movil`:

```
# Windows (PowerShell)
curl.exe -i -X POST http://localhost:8000/api/v1/pedidos -H "Content-Type: application/json" -H "Idempotency-Key: renata-60234-1" -d "@cap07_datos_sin_conexion/pedido-60234.json"
curl.exe -i -X POST http://localhost:8000/api/v1/pedidos -H "Content-Type: application/json" -H "Idempotency-Key: renata-60234-1" -d "@cap07_datos_sin_conexion/pedido-60234.json"
curl.exe -s http://localhost:8000/api/v1/pedidos/60235
node cap07_datos_sin_conexion/demo.mjs
node --test "cap07_datos_sin_conexion/**/*.test.mjs"

# macOS y Linux
curl -i -X POST http://localhost:8000/api/v1/pedidos -H "Content-Type: application/json" -H "Idempotency-Key: renata-60234-1" -d "@cap07_datos_sin_conexion/pedido-60234.json"
curl -i -X POST http://localhost:8000/api/v1/pedidos -H "Content-Type: application/json" -H "Idempotency-Key: renata-60234-1" -d "@cap07_datos_sin_conexion/pedido-60234.json"
curl -s http://localhost:8000/api/v1/pedidos/60235
node cap07_datos_sin_conexion/demo.mjs
node --test "cap07_datos_sin_conexion/**/*.test.mjs"
```

1. Compara lo que imprime el primer `curl` con lo que anota la terminal de la API.
2. En el segundo, busca `Location` e `Idempotent-Replayed`.
3. En la demostración, mira cuántos intentos hizo el sincronizador y qué pedido quedó.
4. Al terminar, detén la API con Ctrl+C (en PowerShell, después `Remove-Item Env:PERDER`).

**Qué observar:** el primer `curl` termina con `curl: (52) Empty reply from server`, pero la API anota el `POST` y la línea `(respuesta perdida a propósito: PERDER=100)`: el pedido se creó y nadie se enteró. El segundo responde `201 Created` con `Location: /api/v1/pedidos/60234` e `Idempotent-Replayed: true`, y el tercero, `404 pedido-no-encontrado`: hay un solo pedido. La demostración arma el carrito de 90.80 sin red, lo deja «por-enviar» con una clave nueva, y al «volver la señal» imprime `intento 1: sin respuesta, espera …` e `intento 2: 201 (Idempotent-Replayed: true)`; el pedido es el 60235, porque es otra compra con otra clave. Las pruebas terminan con `ℹ pass 14`: cada una arranca su propia API en un puerto libre, y una de ellas muestra que con una clave nueva en cada intento aparecen el 60234 y el 60235.

## Offline-first: la base local como fuente de verdad

Con la clave, el reintento es seguro. Pero falta lo principal: que Renata pueda usar la app sin red. La forma habitual de empezar es **primero la red** (*network-first*): la pantalla pide a la API, muestra lo que llega y, si falla, muestra un error. Funciona en la oficina y fracasa en el bus. La alternativa es **offline-first** (primero sin conexión): la app se diseña para funcionar sin red, y la red se usa para sincronizar cuando está.

> **Imagínalo así.** Un vendedor que recorre pueblos lleva su libreta de pedidos. Anota cada pedido en la libreta, le muestra al cliente lo anotado y sigue su ruta; cuando llega a un pueblo con teléfono, llama a la bodega y dicta los pedidos pendientes, tachando cada uno cuando la bodega lo confirma. El cliente nunca espera a la bodega. La libreta es la verdad del vendedor; la llamada es la sincronización.

La guía de arquitectura de Android lo dice con estas palabras en su página sobre apps *offline-first*: la **fuente de datos local** (*local data source*) es la **fuente de verdad canónica** (*canonical source of truth*) de la app, y debe ser la fuente exclusiva de todo lo que las capas superiores leen. La pantalla nunca lee de la red. Lee de la base local, y la red solo escribe en la base local.

La pieza que esconde todo eso es el **repositorio** (*repository*): un objeto que la pantalla usa para leer y cambiar datos, sin saber si vienen de la base, de la red o de las dos. El patrón es del diseño guiado por el dominio y está a fondo en [Backend y APIs](https://aaramirez.github.io/backend/07-patrones-del-backend.html); en el móvil cumple un papel concreto, que el [capítulo 8](https://aaramirez.github.io/aplicaciones-moviles/08-patrones-moviles.html) retoma al ordenar las capas.

*Diagrama: **El repositorio offline-first.** A la izquierda, la pantalla del carrito, que solo habla con el repositorio: le pide «agregar», «quitar» y «comprar» (flechas hacia la derecha) y recibe fotos del estado por una suscripción (flecha punteada de vuelta). En el centro, el repositorio escribe y lee en la base local, una caja con cuatro tablas: productos, carrito, pedidos y cola. Abajo, aparte y en otra franja, el sincronizador lee la cola, manda cada cambio a la API de pedidos a través de la red móvil (una línea punteada con un corte) y escribe la respuesta en la base: el pedido 60234 «creado». Una regla al pie: la pantalla lee de la base; la red solo escribe en la base.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/07-datos-sin-conexion.html#07-diagrama-3))

En el proyecto, `repositorio.mjs` tiene esa forma. `agregar` y `comprar` solo tocan la base local, así que responden igual con red o sin ella. `comprar` no llama a la API: crea un pedido local «por-enviar» con un identificador provisional (`local-` y ocho caracteres de la clave), anota en la cola el cambio que hay que mandar y vacía el carrito.

```
async comprar() {
  const carrito = await leerCarrito();
  const clave = nuevaClave();   // crypto.randomUUID(), una vez por compra
  const pedido = { idLocal: `local-${clave.slice(0, 8)}`, pedidoId: null,
                   estado: "por-enviar", total: totalDe(carrito.lineas), clave };
  await almacen.escribir("pedidos", pedido.idLocal, pedido);
  await cola.encolar({ tipo: "crear-pedido", idLocal: pedido.idLocal, clave,
                       cuerpo: { clienteId: 1042, canal: "app", lineas } });
  await almacen.escribir("carrito", "actual", { lineas: [] });
  await avisar();   // la pantalla recibe la foto nueva
  return pedido;
}
```

La pantalla se suscribe con `repo.suscribir(foto => …)` y se vuelve a dibujar con cada foto. En Android, ese papel lo hace el `Flow` que devuelve Room; en iOS, `@Query` de SwiftData. La consecuencia de diseño es que la interfaz tiene que mostrar estados nuevos: un pedido «por enviar» no es un pedido creado, y Renata debe ver la diferencia (un reloj pequeño, el texto «se enviará cuando haya conexión») en lugar de un número de pedido inventado.

Offline-first no es gratis. La app guarda datos que pueden quedar viejos (el precio de la cafetera pudo cambiar mientras Renata estaba sin señal), tiene que decidir cuándo se vuelven a pedir y debe resolver qué pasa cuando dos copias se editaron por separado. Por eso no todo merece serlo: un carrito y unas notas sí; un saldo bancario o la disponibilidad de un asiento, que solo el servidor sabe, se muestran con la hora de la última actualización o no se muestran sin red.

### Práctica (en el navegador): El carrito en modo avión, en el navegador

Vas a abrir la pantalla del capítulo, que guarda todo en IndexedDB, y a mirarla con las DevTools de Chrome. Desde `tienda-movil`, en una terminal escribe `npm run api` y en otra `npm run servir -- cap07_datos_sin_conexion`. Abre `http://localhost:5173` en Chrome.

1. Abre las DevTools (F12) y activa la barra de dispositivos (*Device Toolbar*, Ctrl+Shift+M) para ver la pantalla con tamaño de teléfono.
2. En la pestaña Red (*Network*), cambia «Sin limitación» por «Sin conexión» (*Offline*). Agrega la cafetera y la olla y toca «Comprar».
3. En la pestaña Aplicación (*Application*), abre Almacenamiento > IndexedDB > tienda-movil y mira las tablas `pedidos` y `cola`. Recarga la página.
4. Vuelve a poner la red en «Sin limitación» y mira el registro del sincronizador y la lista de pedidos.

**Qué observar:** sin conexión, el catálogo sale de la base local (se guardó la primera vez que abriste la página con red), el total dice 90.80 USD y el pedido aparece como `local-…` con la etiqueta «por-enviar», con «Cambios pendientes en la cola: 1». En IndexedDB, la tabla `cola` tiene el cambio con su `clave` y el cuerpo con `canal: "app"`. Después de recargar, nada se perdió. Al volver la red, el registro anota `intento 1: 201` y el pedido pasa a «60234 · 90.80 USD» con «creado»; la cola queda en 0. Si corriste antes la práctica de la terminal sin reiniciar la API, el número será otro. Con la API levantada con `PERDER=100`, el primer intento aparece como `sin respuesta` (la API hizo el trabajo y cortó la conexión) y el segundo, como `201 · Idempotent-Replayed: true`.

## Cola de cambios pendientes y sincronización

Todo lo que la persona hace sin red y que el servidor debe saber se anota en una **cola de cambios pendientes**, que en los sistemas distribuidos se conoce como **bandeja de salida** (*outbox*). Es la libreta del vendedor: cada renglón es un cambio con su tipo, su cuerpo, su clave de idempotencia, cuántas veces se intentó y el último error. Tres propiedades la hacen confiable.

**Vive en la base local, en la misma transacción que el cambio.** Si guardar el pedido y anotarlo en la cola fueran dos pasos sueltos, un cierre de la app entre los dos dejaría un pedido que nunca se envía. Por eso el DAO de Room del fragmento hace `encolar` y `vaciar` dentro de una `@Transaction`, y SwiftData guarda los dos cambios con un solo `save()`.

**Sale en el orden en que entró.** Si Renata crea un pedido y después lo cancela, las dos operaciones deben llegar en ese orden; al revés, la cancelación fallaría con `404`. El sincronizador del proyecto recorre la cola en orden y, si un cambio no pudo enviarse por falta de red, se detiene: los de atrás esperan.

**La clave se fija al encolar.** El sincronizador nunca genera claves: las lee de la cola. Por eso no importa cuántas veces ni cuándo se reintente.

*Diagrama: **La vida de un cambio en la cola.** Una máquina de estados con cuatro cajas. «Pendiente» (amarillo) es donde entra el cambio al tocar «Comprar», con su clave. «Enviando» (azul): el sincronizador lo toma cuando hay red. De «enviando» salen tres flechas: `201` lleva a «confirmado» (verde: el pedido local recibe el 60234 y el cambio sale de la cola); sin respuesta, `429`, `502`, `503` o `504` llevan a «esperar» y de vuelta a «enviando», con las esperas máximas 0,5 s, 1 s, 2 s y 4 s anotadas sobre la flecha; `422` lleva a «rechazado» (naranja: el pedido guarda su código y su `traceId`). Del quinto intento fallido, una flecha vuelve a «pendiente» con el rótulo «la próxima ronda, con la misma clave». Abajo, qué dispara una ronda: volver la red, abrir la app o un trabajo en segundo plano.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/07-datos-sin-conexion.html#07-diagrama-4))

¿Cuándo se vacía la cola? Cuando hay oportunidad: al tocar «Comprar» con red, al recibir el aviso de que volvió la conexión (en el navegador, el evento `online`; en Android, el estado de la red que informa el sistema), al abrir la app y, si la plataforma lo permite, en segundo plano, como se ve en la última sección. Varias de esas señales pueden llegar juntas, así que el sincronizador hace **una sola ronda a la vez**: si llega otra señal mientras trabaja, devuelve la misma promesa en lugar de empezar otra ronda, y no hay dos peticiones del mismo cambio en vuelo.

> **Laboratorio interactivo: Un carrito que se agrega en modo avión y se envía al volver la señal, sin duplicar el pedido**
>
> En el teléfono simulado, pon el modo avión, agrega la Cafetera modelo A y la Olla modelo E y toca «Comprar»: mira la base local, la cola y la clave. Elige qué hace la red al volver (responde bien, pierde la primera respuesta o pierde las dos primeras) y si la app usa la misma clave o una nueva en cada intento. Quita el modo avión y mira cada intento con su espera, lo que anota el servidor y cuántos pedidos quedaron.
>
> Simulado, con las reglas del sincronizador del proyecto: reintenta lo que quedó sin respuesta, espera con *full jitter* y azar fijo en 0,5 (250 y 500 ms antes del segundo y del tercer intento) y lee la clave de la cola. El servidor imita a la API con `PERDER`: guarda la respuesta de cada clave y la repite.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-moviles/07-datos-sin-conexion.html#07-lab-2

## Conflictos: el último gana, fusionar o preguntar

Renata tiene la app en el teléfono y en la tableta, con la misma cuenta. Antes de salir de casa, el carrito estaba igual en los dos: 1 Cafetera modelo A y 1 Olla modelo E, 90,80 USD. En el bus, sin señal, sube la cafetera a 2 en el teléfono. En casa, su hermano usa la tableta, también sin wifi porque se fue la luz, quita la olla y agrega una Agenda modelo A. Cuando los dos dispositivos vuelven a tener red, ¿cuál es el carrito?

Ese es un **conflicto de sincronización** (*sync conflict*): dos copias de los mismos datos cambiaron por separado. La API del curso no guarda carritos (el código de `conflictos.mjs` es la lógica que correría al reconectar), pero el problema es el mismo en cualquier app que se usa en más de un dispositivo, o que deja editar sin red algo que otros también editan. Hay tres respuestas clásicas.

**El último gana** (*last write wins*, LWW). Cada versión lleva la hora en que se editó y se queda entera la más reciente. La guía de Android lo menciona como un enfoque común en apps móviles, y es el más simple: no hay preguntas ni reglas. El costo es que borra en silencio el trabajo del otro dispositivo. Si la tableta editó a las 08:35 y el teléfono a las 08:20, gana la tableta: 1 cafetera y 1 agenda, 30,80 USD, y la segunda cafetera de Renata desapareció. Además depende de los relojes de los dispositivos, que pueden estar desfasados; por eso conviene que la hora la ponga el servidor o que se use un número de versión.

**Fusionar** (*merge*). En lugar de comparar las dos versiones entre sí, se compara cada una con la **versión común** de antes del corte (*base*), producto por producto. Es la **fusión de tres vías** (*three-way merge*), la misma que hace Git con dos ramas:

- si un producto solo cambió de un lado, gana ese cambio;
- si cambió igual de los dos lados, no hay conflicto;
- si cambió distinto de los dos lados, sí lo hay, y hace falta una regla.

Con el carrito de Renata, la cafetera solo cambió en el teléfono (sube a 2), la olla solo cambió en la tableta (sale) y la agenda solo existe en la tableta (entra): 2 cafeteras y 1 agenda, 53,70 USD, sin perder nada.

**Preguntar**. Se fusiona lo que no choca y, solo para lo que choca, se le pregunta a la persona. Si la tableta hubiera puesto la cafetera en 3 mientras el teléfono la ponía en 2, ninguna regla automática sabe qué quería Renata: la app le muestra «En tu teléfono pusiste 2 cafeteras y en tu tableta 3. ¿Cuántas quieres?». Es la estrategia más respetuosa y la más cara: hay que diseñar esa pantalla, y si se abusa de ella la persona se cansa de responder.

```
export function fusionar(base, a, b, regla = (c) => Math.max(c.a, c.b)) {
  for (const id of ids(base, a, b)) {
    const v0 = cantidad(base, id), va = cantidad(a, id), vb = cantidad(b, id);
    if (va === vb) lineas[id] = va;        // cambiaron igual, o no cambiaron
    else if (va === v0) lineas[id] = vb;   // solo cambió b
    else if (vb === v0) lineas[id] = va;   // solo cambió a
    else conflictos.push({ productoId: Number(id), base: v0, a: va, b: vb });
  }
  // …
}
```

*Diagrama: **El mismo conflicto con tres estrategias.** Arriba, la base: 1 Cafetera y 1 Olla, 90,80. Debajo, dos columnas: el teléfono a las 08:20 (2 Cafeteras, 1 Olla) y la tableta a las 08:35 (1 Cafetera, 1 Agenda). Abajo, tres resultados lado a lado. «El último gana»: 1 Cafetera y 1 Agenda, 30,80, con la segunda cafetera tachada en naranja («se perdió»). «Fusionar»: 2 Cafeteras y 1 Agenda, 53,70, cada línea marcada con el dispositivo que la aportó. «Preguntar», en el caso de que la tableta haya puesto 3 cafeteras: la Agenda ya fusionada y un recuadro con la pregunta «¿2 o 3 cafeteras?». Al pie, qué cuesta cada una: perder datos, escribir reglas, diseñar una pantalla.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/07-datos-sin-conexion.html#07-diagrama-5))

Hay una cuarta familia, para cuando los datos se editan mucho y en muchos dispositivos a la vez: los **CRDT** (*Conflict-free Replicated Data Types*, tipos de datos replicados sin conflictos), estructuras de datos diseñadas para que cualquier orden de fusión dé el mismo resultado, sin preguntar. Las usan los editores colaborativos, y bibliotecas como Automerge y Yjs las ofrecen listas. El ensayo *Local-first software* de Ink & Switch (2019) defiende llevarlas a las apps de todos los días; para un carrito, una fusión por línea suele bastar.

> **Laboratorio interactivo: Sincronización con conflictos: el carrito de Renata editado sin red en el teléfono y en la tableta**
>
> Parte del carrito común (1 Cafetera modelo A y 1 Olla modelo E, 90,80 USD). Edita sin red el teléfono y la tableta: cambia cantidades, quita o agrega productos, y mueve la hora de edición de cada uno. Elige la estrategia (el último gana, fusionar o preguntar), reconecta y mira el carrito final, su total, qué línea aportó cada dispositivo, qué se perdió y qué conflictos quedan. Con «preguntar», elige la respuesta de Renata.
>
> Edita con − y +, mueve la hora de cada edición y elige la estrategia. Simulado, con la lógica de `conflictos.mjs`.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-moviles/07-datos-sin-conexion.html#07-lab-1

## Datos en tiempo real y en segundo plano

Hasta aquí, la app pide datos cuando se abre o cuando cambia algo. Hay datos que conviene recibir sin pedirlos: que el pedido 59521 salió, que el pago del 60234 se aprobó. Y hay trabajo que conviene hacer aunque la app no esté abierta, como vaciar la cola a las tres de la mañana. En el teléfono, las dos cosas chocan con el ciclo de vida: el sistema suspende la app en segundo plano para ahorrar batería, y con ella su red.

**Con la app abierta**, sirven las mismas técnicas que en la web. La consulta periódica (*polling*) pregunta cada tanto; los **Server-Sent Events** (SSE, eventos enviados por el servidor) dejan una conexión abierta por la que el servidor avisa, y la API del proyecto los usa para el avance de un pago, como explican [Backend y APIs](https://aaramirez.github.io/backend/17-asincronas-y-webhooks.html) y el capítulo 5 de Frontend; los **WebSockets** abren un canal en los dos sentidos. Todos sirven mientras la app está activa. Al pasar a segundo plano, la conexión se corta y hay que retomarla al volver, con `Last-Event-ID` en el caso de SSE.

**Con la app cerrada**, la única forma fiable de avisar es una **notificación *push***, que entrega el servicio del sistema (APNs en iOS, FCM en Android) y que el [capítulo 6](https://aaramirez.github.io/aplicaciones-moviles/06-ciclo-de-vida.html) siguió desde el servidor hasta la pantalla. Un *push* puede mostrar «Tu pedido 59521 salió» y, además, despertar la app un momento para que actualice su base local. La regla práctica es que el *push* avisa, pero no es la fuente de verdad: los avisos pueden llegar tarde, duplicados o no llegar, así que la app, al abrirse, vuelve a pedir el estado a la API.

**El trabajo en segundo plano** lo agenda el sistema, no la app. En Android, **WorkManager** corre un trabajo cuando se cumplen sus condiciones (por ejemplo, «con red») aunque la app esté cerrada o el teléfono se reinicie; si el trabajo devuelve `Result.retry()`, lo repite con una espera que no puede ser menor de 10 segundos, lineal o exponencial. En iOS, **BGTaskScheduler** (desde iOS 13) pide tiempo de ejecución para tareas de refresco o de procesamiento, y el sistema decide cuándo darlo según el uso, la batería y la red. En la web, la API de **sincronización en segundo plano** (*Background Synchronization API*) deja que un Service Worker reintente cuando vuelve la red, pero no está en todos los navegadores. Los límites exactos de cada sistema están en el capítulo 6.

```
val trabajo = OneTimeWorkRequestBuilder<SincronizarWorker>()
    .setConstraints(Constraints.Builder()
        .setRequiredNetworkType(NetworkType.CONNECTED).build())
    .setBackoffCriteria(BackoffPolicy.EXPONENTIAL, 10, TimeUnit.SECONDS)
    .build()
WorkManager.getInstance(contexto)
    .enqueueUniqueWork("sincronizar", ExistingWorkPolicy.KEEP, trabajo)
```

`enqueueUniqueWork` con `KEEP` es la versión del sistema de «una sola ronda a la vez»: si ya hay una sincronización en la fila, no agrega otra. Y como el sincronizador lee las claves de la cola, no importa si la ronda la empezó la app abierta, el aviso de red o WorkManager: el 60234 se crea una sola vez.

> **En la práctica.** Las plataformas ya empujan hacia este diseño. La guía de arquitectura de Android dedica una página a las apps *offline-first*, con la fuente local como verdad, la cola de escrituras y WorkManager para sincronizar. Cloud Firestore, la base de Firebase, trae la persistencia sin conexión activada por omisión en Android y en las plataformas de Apple (en la web hay que activarla): la app escribe en su copia local y el SDK sincroniza cuando hay red. Hay productos dedicados a sincronizar una base SQLite del teléfono con una del servidor, y bibliotecas de CRDT para la edición en varios dispositivos. Ninguno decide por el equipo lo que este capítulo dejó claro: qué datos merecen funcionar sin red, cómo se ve un pedido «por enviar» y qué pasa con un conflicto. Eso es diseño, y conviene escribirlo antes de elegir la herramienta.

## Lo que te llevas

**Repositorio con offline-first: la pantalla lee de la base local y la sincronización trabaja aparte.** Cada dato tiene su lugar: las preferencias en UserDefaults o DataStore, los archivos en la carpeta de la app, los registros en una base local sobre SQLite (Room, Core Data o SwiftData, IndexedDB en la web) y los secretos en el llavero. La API se consume con sus lineamientos (sobre `data`, errores con `traceId`, cursor) y lo que llega se guarda. La red móvil pierde respuestas, así que todo `POST` lleva una clave de idempotencia que se genera una vez por intención y se guarda en la base junto al cambio, y los reintentos esperan cada vez más, con azar y con un tope. La pantalla habla solo con el repositorio, que escribe en la base y anota en una cola, en la misma transacción, lo que el servidor debe saber; un sincronizador vacía esa cola en orden, una ronda a la vez, cuando hay red. Cuando dos dispositivos editan lo mismo, se elige a conciencia entre el último gana, fusionar con la versión común o preguntar. Y lo que llega sin pedirlo entra por SSE con la app abierta y por *push* con la app cerrada, sin dejar de preguntar a la API al volver. El capítulo siguiente ordena estas piezas en capas y patrones.

## Pruébate

### Pruébate

- **¿Por qué un token no va en UserDefaults ni en SharedPreferences?**
  Respuesta: Porque son almacenes de preferencias sin protección especial; los secretos van en el llavero del sistema (Keychain o Keystore), que es tema del capítulo 9.
- **¿Por qué la clave de idempotencia de un pedido se guarda en la base local y no en una variable?**
  Respuesta: Porque el sistema puede cerrar la app entre un intento y el siguiente. Si la clave se pierde, el reintento de mañana iría con otra clave y el servidor crearía un segundo pedido.
- **El sincronizador recibe un `422 pedido-invalido`. ¿Lo reintenta?**
  Respuesta: No. Un 422 va a dar lo mismo siempre: el pedido local queda rechazado con su código y su `traceId`, el cambio sale de la cola y se le avisa a la persona.
- **¿Qué quiere decir que la base local es la fuente de verdad?**
  Respuesta: Que la pantalla lee solo de la base local, nunca de la red; la red escribe en la base y la pantalla se entera por la suscripción.
- **¿Por qué guardar el pedido y anotarlo en la cola debe ser una sola transacción?**
  Respuesta: Porque si la app se cierra entre los dos pasos, quedaría un pedido que nunca se envía o un envío de un pedido que no existe.
- **En el ejemplo del capítulo, ¿qué carrito deja la fusión de tres vías y por qué el último gana deja otro?**
  Respuesta: La fusión deja 2 cafeteras y 1 agenda (53,70), porque cada línea cambió de un solo lado. El último gana se queda entera con la tableta (1 cafetera y 1 agenda, 30,80) y pierde la cafetera que se agregó en el teléfono.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el modo WAL (*write-ahead logging*) de SQLite y por qué ayuda cuando una app lee y escribe a la vez?
   Pista: busca «SQLite write-ahead logging».
2. ¿Qué son las migraciones de Room y qué pasa con los datos de la persona si la versión de la base sube sin una migración?
   Pista: busca «Room migrations fallbackToDestructiveMigration».
3. ¿Qué es un reloj de Lamport y por qué se usa en lugar de la hora del teléfono para ordenar cambios?
   Pista: busca «Lamport timestamps» y «vector clocks».
4. ¿Cuánto espacio puede usar una página en IndexedDB y qué hace el navegador cuando el disco se llena?
   Pista: busca «storage quotas and eviction criteria MDN».
5. ¿Qué es la API Network Information y por qué una app querría saber si la conexión es lenta o tiene datos limitados?
   Pista: busca «Network Information API saveData».

## Para saber más

### Para saber más

- [Build an offline-first app](https://developer.android.com/topic/architecture/data-layer/offline-first) · la guía de Android: fuente local de verdad, escrituras en cola, conflictos y WorkManager, en inglés
- [Save data in a local database using Room](https://developer.android.com/training/data-storage/room) · entidades, DAO y base de datos en la documentación de Android, en inglés
- [SwiftData](https://developer.apple.com/documentation/swiftdata) · la documentación de Apple de @Model, ModelContainer y @Query, en inglés
- [IndexedDB API](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API) · la base de objetos del navegador en MDN, en inglés
- [Exponential Backoff And Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/) · por qué la espera exponencial necesita azar, en el blog de arquitectura de AWS, en inglés
- [Local-first software](https://www.inkandswitch.com/essay/local-first/) · el ensayo de Ink & Switch sobre apps que funcionan sin servidor y los CRDT, en inglés

---

# Patrones de arquitectura móvil

*La pantalla del carrito de la app de Tienda Ejemplo empezó con un botón y un total, y en tres meses ya pide a la API, guarda en la base local, valida cantidades, formatea precios y decide a qué pantalla ir. Todo en un solo archivo que nadie se atreve a tocar. Este capítulo sigue un mismo flujo, agregar al carrito la cafetera y la olla de Renata hasta 90,80 USD, a través de los patrones que las apps fueron adoptando para no ahogarse: el controlador masivo de MVC, la vista pasiva de MVP, el estado observable de MVVM, el estado único de MVI con un depurador que retrocede en el tiempo, y los eventos y estados de BLoC. Termina con las capas de la arquitectura limpia, el repositorio, los coordinadores de navegación y la inyección de dependencias que lo une todo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aplicaciones-moviles/08-patrones-moviles.html.

## El controlador masivo: por qué el MVC de las primeras apps no alcanzó

En el [capítulo 7](https://aaramirez.github.io/aplicaciones-moviles/07-datos-sin-conexion.html), Esteban Arango construyó un repositorio que guarda el carrito de Renata Ortiz en la base local y lo sincroniza cuando hay red. Ahora tiene que conectarlo con la pantalla, y la pregunta es dónde va cada cosa: quién recibe el toque en «Agregar», quién pide el producto, quién calcula el total, quién formatea «90.80 USD» y quién decide que después de agregar se abre el carrito. La respuesta de cada patrón de este capítulo es distinta, y para compararlas el capítulo usa siempre el mismo flujo: agregar la Cafetera modelo A (22,90) y la Olla modelo E (67,90).

> **Imagínalo así.** Un restaurante pequeño empieza con una sola persona que toma el pedido, cocina, cobra y lava los platos. Funciona con tres mesas. Con treinta, esa persona es un cuello de botella: si se enferma, el restaurante cierra, y si alguien quiere aprender a cocinar tiene que aprender también a cobrar. Los restaurantes que crecen separan el salón, la cocina y la caja, y se pasan las órdenes por una ventanilla con reglas claras.

**MVC** (*Model-View-Controller*, modelo, vista y controlador) nació a fines de los años setenta con Trygve Reenskaug, en el Xerox PARC, para las interfaces de Smalltalk; su historia en la web está en [Aplicaciones web](https://aaramirez.github.io/aplicaciones-web/10-mvc-en-el-cliente.html). El modelo guarda los datos y las reglas, la vista los dibuja y el controlador traduce lo que hace la persona. El kit de interfaz de las primeras apps de iPhone, UIKit, lo adoptó con una pieza central, el `UIViewController`: un controlador por pantalla, unido a su vista por referencias (*outlets*) y por acciones.

En la práctica, el controlador quedó en el medio de todo. La vista de UIKit es del sistema, el modelo suele ser una estructura sin comportamiento, y todo lo demás cae en el controlador: pedir a la red, aplicar las reglas del negocio, formatear, guardar y navegar. La comunidad de iOS le puso un nombre en broma a ese resultado, el **controlador masivo** (*Massive View Controller*), que juega con la misma sigla. En Android pasó lo mismo con las `Activity` y los `Fragment`. El proyecto trae uno, escrito así a propósito, en `cap08_patrones_moviles/mvc/ControladorCarrito.mjs`:

```
async alTocarAgregar(productoId) {
  this.vista.boton.habilitado = false;              // vista
  const res = await fetch(URL_API);                 // red, con la URL fija
  const p = (await res.json()).data.find((x) => x.productoId === productoId);
  if (linea && linea.cantidad >= 20) throw …;       // regla del negocio
  this.vista.etiquetaTotal.texto =                  // formato
    `Total: ${(totalCent / 100).toFixed(2)} USD`;
  localStorage.setItem("carrito", JSON.stringify(this.lineas));  // persistencia
}
```

*Diagrama: **El controlador masivo y lo que se lleva por delante.** En el centro, una caja grande, «ControladorCarrito», con cinco franjas apiladas: manejar la vista, pedir a la red, reglas del carrito, formato del dinero, guardar. A la izquierda, la vista con sus *outlets* (botón, total, insignia), unida por muchas flechas. A la derecha, tres cosas que el controlador toca directamente: `fetch` a una URL fija, `localStorage` y la pantalla siguiente. Abajo, en naranja, lo que eso cuesta: para probar que el total suma 90,80 hay que reemplazar `fetch` para todo el proceso y armar todos los *outlets*; la regla de las 20 unidades no se puede reutilizar en la tableta; y un cambio de formato obliga a tocar el mismo archivo que la red.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/08-patrones-moviles.html#08-diagrama-1))

El problema no es estético. Para probar que el total suma bien hay que reemplazar `fetch` para todo el proceso y armar todos los *outlets*, aunque solo interese una suma. La regla de «máximo 20 unidades» no se puede usar en otra pantalla. Y el controlador no deja inyectar un repositorio falso, porque no recibe ninguno: la prueba `ControladorCarrito.rojo.mjs` se lo pide y queda en rojo. Todos los patrones que siguen hacen lo mismo con ese controlador: sacarle responsabilidades y dejar a cada una en un objeto que se pueda probar sin pantalla.

### Práctica (en la terminal): Las pruebas de cada patrón y la prueba roja

Vas a correr las pruebas del capítulo, que prueban el mismo «agregar al carrito» con cada patrón, y la prueba que falla a propósito. Necesitas Node 22.18 o más nuevo y el proyecto `tienda-movil` (cómo descargarlo está en la primera práctica del capítulo 7). Desde la carpeta `tienda-movil`:

```
node --test "cap08_patrones_moviles/**/*.test.mjs"
node --test cap08_patrones_moviles/mvc/ControladorCarrito.rojo.mjs
```

1. En la primera salida, busca qué pruebas necesitaron una vista falsa y cuáles no necesitaron ninguna vista.
2. Mira cuánto tardó la prueba del contenedor que usa la API real frente a las demás.
3. En la segunda, lee el error y el comentario del archivo `.rojo.mjs`.

**Qué observar:** la primera termina con `ℹ tests 17` y `ℹ pass 17`. La del controlador masivo tuvo que reemplazar `globalThis.fetch`; la del presentador usa una vista falsa que anota llamadas; las del ViewModel, la tienda de MVI y el BLoC no usan ninguna vista, solo miran el estado. La del contenedor tarda unos cientos de milisegundos porque arranca la API en un puerto libre; las demás, unos pocos. La prueba roja termina con `ℹ fail 1` y `AssertionError`: esperaba `'Total: 1.00 USD'` con el repositorio falso y obtuvo `''`, porque el controlador ignoró el repositorio y llamó a la red por su cuenta. Si tienes la API corriendo en el puerto 8000, el total que obtiene es el de los precios reales, y la prueba falla igual.

## MVP: la vista pasiva

El primer paso es sacar la lógica de la vista. **MVP** (*Model-View-Presenter*, modelo, vista y presentador) viene de Taligent, una empresa conjunta de Apple, IBM y HP de los años noventa, y en Android tuvo su época antes de que llegaran los componentes de arquitectura. Su variante más estricta es la **vista pasiva** (*Passive View*), como la describió Martin Fowler en 2006: la vista no decide nada. Solo sabe mostrar lo que le dicen y avisar que la tocaron.

El **presentador** (*presenter*) recibe ese aviso, le pide al repositorio lo que haga falta y le dice a la vista qué mostrar, a través de una interfaz que el presentador conoce y la vista implementa:

```
// La interfaz de la vista: mostrarCargando(siOno), mostrarCarrito(resumen), mostrarError(mensaje)
async alTocarAgregar(productoId) {
  this.vista.mostrarCargando(true);
  try {
    const { lineas } = await this.repositorio.agregar(productoId);
    this.vista.mostrarCarrito(resumen(lineas));   // { lineas, total: "22.90", unidades: 1 }
  } catch (e) {
    this.vista.mostrarError("No pudimos agregar el producto.");
  } finally {
    this.vista.mostrarCargando(false);
  }
}
```

El presentador no importa nada de la plataforma: ni UIKit, ni Android, ni el DOM. Se prueba con una vista falsa que anota cada llamada, y la prueba comprueba el orden exacto: `["cargando", true]`, `["carrito", "22.90", 1]`, `["cargando", false]`. El repositorio también llega de afuera, así que la prueba le pasa uno falso que puede fallar a voluntad.

MVP tiene un costo que se nota en pantallas grandes: la interfaz de la vista crece con cada cosa que se muestra (`mostrarTotal`, `mostrarInsignia`, `ocultarBoton`…), y el presentador tiene que acordarse de llamarlas a todas, en el orden correcto, en cada caso. Además, el presentador guarda una referencia a la vista, y en Android eso obliga a soltarla cuando la `Activity` se destruye al girar el teléfono, como vio el [capítulo 6](https://aaramirez.github.io/aplicaciones-moviles/06-ciclo-de-vida.html), para no retener una pantalla que ya no existe.

## MVVM: estado observable y la vista que se enlaza

**MVVM** (*Model-View-ViewModel*, modelo, vista y modelo de la vista) da la vuelta a esa relación. John Gossman lo presentó en 2005 para WPF, en Microsoft, y su historia en la web también está en [Aplicaciones web](https://aaramirez.github.io/aplicaciones-web/10-mvc-en-el-cliente.html). En lugar de que el presentador le diga a la vista qué hacer, el **ViewModel** expone un **estado observable** (*observable state*), lo que la pantalla debe mostrar, y la vista se **enlaza** (*binds*) a él: cada vez que el estado cambia, la vista se vuelve a dibujar sola. El ViewModel no conoce la vista. Ni siquiera sabe si hay una.

> **Imagínalo así.** El presentador de MVP es un director de orquesta que le dice a cada músico qué tocar y cuándo. El ViewModel es una partitura en un atril: cambia la partitura y cada músico que la está mirando toca lo nuevo, sin que nadie le hable. Si un músico se va, la partitura sigue ahí para el que llegue.

Esta forma calza con las interfaces declarativas de los capítulos 2 y 3, donde la interfaz es una función del estado. En Android, el `ViewModel` de Jetpack expone un `StateFlow` que la función composable lee con `collectAsStateWithLifecycle()`, y además sobrevive a girar la pantalla. En iOS, una clase con la macro `@Observable` (iOS 17 o más nuevo) avisa a SwiftUI qué propiedades leyó cada vista. En Flutter, la guía oficial de arquitectura recomienda MVVM: vistas, *view models* y repositorios. El proyecto trae la versión en Kotlin para leer en `fragmentos/CarritoViewModel.kt`:

```
class CarritoViewModel(private val repositorio: RepositorioCarrito) : ViewModel() {
    private val _estado = MutableStateFlow(CarritoUiState())
    val estado: StateFlow<CarritoUiState> = _estado.asStateFlow()   // la vista solo lee

    fun agregar(productoId: Int) {
        viewModelScope.launch {
            _estado.update { it.copy(cargando = true, error = null) }
            val lineas = repositorio.agregar(productoId)
            _estado.update { it.copy(cargando = false, lineas = lineas) }
        }
    }
}

@Composable
fun PantallaCarrito(vm: CarritoViewModel) {
    val estado by vm.estado.collectAsStateWithLifecycle()
    Text("Total: %d.%02d USD".format(estado.totalCent / 100, estado.totalCent % 100))
}
```

La versión en JavaScript, `mvvm/CarritoViewModel.mjs`, usa un observable mínimo de quince líneas y hace lo mismo. Su prueba se suscribe al estado y anota lo que ve: `"listo 22.90"`, `"cargando 22.90"`, `"listo 90.80"`. No hay vista falsa: basta con mirar el estado. Y el estado es inmutable (`Object.freeze`), así que la vista no puede cambiarlo por su cuenta; para cambiar algo, llama a una función del ViewModel.

MVVM deja una pregunta abierta: si el ViewModel tiene varias propiedades que cambian en distintos momentos (`cargando`, `lineas`, `error`), ¿pueden quedar en una combinación imposible, como «cargando» y «error» a la vez? Con cuidado, no; sin cuidado, sí. Los dos patrones que siguen responden con un estado único y reglas más estrictas sobre quién lo cambia.

## MVI: intenciones, un solo estado y flujo unidireccional

**MVI** (*Model-View-Intent*, modelo, vista e intención) viene de Cycle.js, una biblioteca de JavaScript de André Staltz, y de la misma familia que Flux y Redux, que el [capítulo 12 de Frontend](https://aaramirez.github.io/frontend/12-patrones.html) explica para la web. Sus reglas son tres:

1. **La vista solo emite intenciones** (*intents*): «quiere agregar el producto 40», «quiere cerrar el error». No llama a funciones con efectos.
2. **Hay un solo estado** para toda la pantalla, inmutable, que describe todo lo que se ve.
3. **El estado nuevo lo calcula una función pura**, el **reductor** (*reducer*): recibe el estado actual y un resultado («empezó la carga», «el carrito cambió», «falló») y devuelve el estado siguiente, sin efectos.

El flujo va en un solo sentido, el **flujo unidireccional de datos** (*unidirectional data flow*, UDF), que la guía de arquitectura de Android recomienda para la capa de interfaz: intención, efecto con el repositorio, resultado, reductor, estado y vista, y de nuevo una intención.

*Diagrama: **El ciclo de MVI y su historial.** Un ciclo de cinco cajas unidas por flechas en un solo sentido: la vista emite la intención `agregar(40)`; la tienda la pasa al efecto, que llama a `repositorio.agregar(40)`; el efecto produce los resultados `carga-empezada` y `carrito-cambiado`; el reductor puro calcula el estado nuevo `{ cargando: false, total: "22.90" }`; la vista lo dibuja. Debajo, una cinta con los siete estados del historial numerados del 0 al 6 (0,00, 0,00, 22,90, 22,90, 90,80, 90,80, 67,90) y una flecha curva que vuelve del 6 al 4: «el depurador dibuja el estado 4 sin cambiar el presente». A la derecha, la regla: el reductor no llama a la red ni a la base; por eso se puede repetir.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/08-patrones-moviles.html#08-diagrama-2))

```
export function reductor(estado, resultado) {
  switch (resultado.tipo) {
    case "carga-empezada":   return { ...estado, cargando: true, error: null };
    case "carrito-cambiado": return { ...estado, cargando: false, ...resumen(resultado.lineas) };
    case "fallo":            return { ...estado, cargando: false, error: resultado.mensaje };
    default:                 return estado;
  }
}
```

Que el reductor sea puro tiene una consecuencia que parece magia: si se guardan los resultados en orden, cualquier estado del pasado se puede volver a calcular, y cualquier estado guardado se puede volver a dibujar. Es el **depurador que retrocede en el tiempo** (*time-travel debugging*), que Dan Abramov mostró al presentar Redux en 2015 y que hoy trae la extensión Redux DevTools. La tienda de MVI del proyecto guarda el historial y `mvi/depurador.mjs` deja ir a cualquier paso: agregar la cafetera y la olla y quitar la cafetera deja siete estados, y `irA(4)` devuelve el de 90,80 mientras el presente sigue en 67,90. La prueba también comprueba que repetir los resultados desde el estado inicial da exactamente el mismo estado final.

> **Laboratorio interactivo: Un depurador de MVI: retrocede en el tiempo por los estados de la pantalla**
>
> En el teléfono simulado, toca los botones de la pantalla del carrito (agregar la cafetera, agregar la olla, quitar, y una agregada que falla por falta de red) y mira cómo cada intención produce resultados y estados en el historial. Mueve el deslizador del depurador para volver a cualquier estado: el teléfono dibuja ese estado y el presente no cambia. Si emites una intención mientras miras el pasado, mira qué pasa con los estados que venían después.
>
> Cada intención produce dos resultados (empieza la carga; el carrito cambia o falla) y cada resultado, un estado guardado. Simulado, con el reductor de `mvi/tienda.mjs`.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-moviles/08-patrones-moviles.html#08-lab-2

En Android, MVI se escribe con un `ViewModel` que expone un solo `StateFlow` y recibe intenciones por una función; bibliotecas como Orbit lo formalizan. En iOS, The Composable Architecture (TCA), de Point-Free, aplica la misma idea con reductores y acciones. El reductor en Kotlin puro del proyecto se puede correr sin Android.

### Práctica (en el navegador): El reductor de MVI en Kotlin Playground

Vas a correr el reductor en Kotlin en el navegador, sin instalar nada y sin cuenta. Abre `cap08_patrones_moviles/fragmentos/ReductorCarrito.kt` del proyecto en un editor de texto y copia todo su contenido.

1. Abre https://play.kotlinlang.org y reemplaza el código de ejemplo por el que copiaste.
2. Toca «Run» y lee la salida.
3. Cambia el segundo `Resultado.CarritoCambiado` para que la olla tenga `cantidad` 2 y vuelve a correrlo.
4. Agrega al final de la lista de resultados un `Resultado.Fallo("Sin conexión.")` y mira el último estado.

**Qué observar:** la salida muestra cinco estados, del `paso 0` con `total=0.00` al `paso 4` con `total=90.80`, y la línea `volver al paso 2: total=22.90`: el historial de `runningFold` es el depurador. Con dos ollas, el último total es `158.70`. Con el fallo, aparece un `paso 5` con `cargando=false` y el mismo total del paso 4: el reductor solo agrega el error y no toca las líneas. Es la misma salida que da `kotlinc` en la terminal, como dice el README del capítulo. La interfaz sellada (`sealed interface`) hace que el `when` del reductor no compile si falta un caso.

## BLoC en Flutter: eventos que entran y estados que salen

En Flutter, el patrón con nombre propio es **BLoC** (*Business Logic Component*, componente de lógica de negocio). Lo concibieron en Google Cong Hui, Paolo Soares y Wenfan Huang, y Soares lo presentó en la DartConf de enero de 2018 como una forma de compartir la lógica entre las apps de Flutter y las web de AngularDart. La idea es una caja con una entrada y una salida: **entran eventos** (lo que pasó en la pantalla) y **salen estados** (lo que se dibuja), por flujos (*streams*) de Dart. La lógica de adentro no sabe nada de la interfaz.

El paquete `bloc`, de Felix Angelov, es la forma más usada de escribirlo. Cada evento se registra con `on<Evento>((evento, emit) …)`, y el manejador emite uno o más estados. En la pantalla, el widget `BlocBuilder` del paquete `flutter_bloc` se reconstruye con cada estado nuevo. Este es el fragmento del proyecto, `fragmentos/carrito_bloc.dart`, que corre con el SDK de Dart y el paquete `bloc` 9.2.2:

```
class CarritoBloc extends Bloc<EventoCarrito, EstadoCarrito> {
  CarritoBloc(this._repositorio) : super(const CarritoInicial()) {
    on<ProductoAgregado>((evento, emit) async {
      emit(CarritoCargando(state.lineas));
      try {
        emit(CarritoListo(await _repositorio.agregar(evento.productoId)));
      } catch (_) {
        emit(CarritoConError(state.lineas, 'No pudimos agregar el producto.'));
      }
    });
  }
  final RepositorioCarrito _repositorio;
}
```

Al mandarle `ProductoAgregado(40)` y después `ProductoAgregado(61)`, imprime `CarritoCargando 0.00`, `CarritoListo 22.90`, `CarritoCargando 22.90` y `CarritoListo 90.80`. Las pruebas con el paquete `bloc_test` tienen esa misma forma: se arma el BLoC, se le mandan eventos y se compara la lista de estados emitidos. La versión en JavaScript, `bloc/CarritoBloc.mjs`, imita la forma del paquete y su prueba compara la misma lista.

*Diagrama: **El evento `ProductoAgregado(40)` atraviesa el BLoC.** Cuatro participantes: el botón de la pantalla, el `CarritoBloc`, el repositorio y el `BlocBuilder`. ① El botón llama a `bloc.add(ProductoAgregado(40))`. ② El manejador `on<ProductoAgregado>` emite `CarritoCargando` y el `BlocBuilder` se reconstruye con el botón desactivado. ③ El BLoC llama a `repositorio.agregar(40)`. ④ El repositorio devuelve las líneas. ⑤ El BLoC emite `CarritoListo` con 22,90 y el `BlocBuilder` dibuja el total. A la derecha, dos franjas: «entran eventos» (solo `add`) y «salen estados» (solo el flujo). Abajo, en gris, el camino del error: `CarritoConError` con las líneas anteriores.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/08-patrones-moviles.html#08-diagrama-3))

BLoC y MVI se parecen mucho: estado único, flujo en un sentido, la vista que solo avisa. La diferencia es de forma. MVI separa el reductor puro de los efectos; en BLoC, el manejador de cada evento hace las dos cosas y emite directamente. Y un detalle práctico: por omisión, el paquete `bloc` atiende a la vez los eventos de un mismo tipo, y el paquete `bloc_concurrency` ofrece transformadores como `sequential()` para atenderlos de a uno; el BLoC en JavaScript del proyecto los atiende siempre en orden. Flutter tiene otras opciones para el estado, como Provider y Riverpod, y su guía oficial usa MVVM; BLoC sigue siendo común en apps grandes porque obliga a que todo cambio entre por un evento con nombre.

*Diagrama: **Cinco patrones lado a lado.** Cinco columnas: MVC, MVP, MVVM, MVI y BLoC. En cada una, el mismo flujo «agregar al carrito» con sus cajas y flechas: en MVC, la vista y el controlador se tocan en los dos sentidos y el controlador habla con la red; en MVP, la vista avisa al presentador y el presentador llama a la interfaz de la vista; en MVVM, la vista llama a una función y observa el estado (flecha punteada); en MVI, la vista emite una intención, el reductor calcula y el estado único vuelve; en BLoC, entra un evento y sale un estado. Debajo de cada columna, tres filas: quién conoce a la vista (el controlador, el presentador, nadie, nadie, nadie), cuántos estados (muchos sueltos, los que diga la interfaz, varias propiedades, uno, uno por emisión) y cómo se prueba (con `fetch` reemplazado, con una vista falsa, mirando el estado, con el reductor solo, comparando la lista de estados).* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/08-patrones-moviles.html#08-diagrama-4))

> **Laboratorio interactivo: El mismo flujo de «agregar al carrito» en MVVM y en BLoC: sigue el evento hasta la pantalla**
>
> Dos teléfonos simulados lado a lado: el de la izquierda con MVVM y el de la derecha con BLoC. Toca «Agregar» en uno de los dos o en ambos y avanza paso a paso: mira qué pieza se activa en cada momento (la vista, el ViewModel o el BLoC, el repositorio y el estado), qué mensaje viaja y qué dibuja la pantalla. Haz que el repositorio falle para ver el camino del error, y compara cuántos pasos y cuántos estados necesitó cada patrón.
>
> Los dos teléfonos usan el mismo repositorio inyectado. Simulado, con la lógica de `mvvm/CarritoViewModel.mjs` y `bloc/CarritoBloc.mjs`.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-moviles/08-patrones-moviles.html#08-lab-1

## Arquitectura limpia en móvil y el repositorio

MVP, MVVM, MVI y BLoC ordenan la **capa de presentación**: cómo llega un toque al estado y el estado a la pantalla. Falta ordenar lo que está detrás. La respuesta más citada es la **arquitectura limpia** (*Clean Architecture*), que Robert C. Martin describió en su blog en 2012: el código se separa en capas concéntricas, y **las dependencias apuntan solo hacia adentro**. Las reglas del negocio no conocen la base de datos, ni la red, ni la interfaz; son la base y la interfaz las que conocen a las reglas. Esa arquitectura y sus parientes del lado del servidor, como la hexagonal, están en [Backend y APIs](https://aaramirez.github.io/backend/05-centradas-en-el-dominio.html); cuándo vale la pena una arquitectura así, en [Ingeniería de software](https://aaramirez.github.io/desarrollo-de-aplicaciones/09-arquitectura-como-decision.html).

En una app, la versión práctica tiene tres capas, y la guía de arquitectura de Android las nombra casi igual:

- **Presentación** (*UI layer*): las pantallas y sus ViewModel, presentadores o BLoC.
- **Dominio** (*domain layer*), opcional: las reglas puras (el total en centavos, el máximo de 20 unidades) y los **casos de uso** (*use cases*), funciones como «agregar al carrito» que combinan varios repositorios. En el proyecto, `dominio.mjs`.
- **Datos** (*data layer*): los **repositorios** y, detrás de ellos, las fuentes de datos (la base local y la API).

*Diagrama: **Las capas de la app y la raíz de composición.** Tres franjas horizontales. Arriba, presentación: la pantalla del carrito y su `CarritoViewModel` (o `CarritoBloc`). En el medio, dominio: `dominio.mjs` con «agregar línea», «total en centavos» y «máximo 20». Abajo, datos: la interfaz `RepositorioCarrito` (leer, agregar, quitar) con dos implementaciones, el repositorio falso en memoria y el real, que usa la base local y la cola del capítulo 7 y el catálogo de la API. Las flechas de dependencia apuntan hacia el dominio y hacia la interfaz, nunca hacia la base ni hacia la red. A un costado, una caja «contenedor.mjs» (la raíz de composición) con dos cables: en pruebas conecta el repositorio falso, en la app el real. Al pie: el ViewModel no sabe cuál le tocó.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/08-patrones-moviles.html#08-diagrama-5))

El **repositorio** es la bisagra. Para la presentación, es una interfaz con tres funciones (`leer`, `agregar` y `quitar`) que devuelven el carrito. Detrás puede haber cualquier cosa. El proyecto tiene dos implementaciones con la misma forma: `crearRepositorioFalso`, en memoria, que puede fallar a voluntad para las pruebas, y `crearRepositorioReal`, que toma el catálogo de la API de pedidos y guarda el carrito en el repositorio *offline-first* del capítulo 7, con su base local y su cola. El ViewModel, el BLoC y la tienda de MVI no saben cuál les tocó, y la prueba del contenedor lo comprueba: el mismo ViewModel suma 90.80 con los precios de la API real.

Conviene no exagerar. Una app pequeña con tres pantallas no necesita casos de uso para cada botón: un caso de uso que solo llama a un repositorio agrega un archivo sin agregar nada más. La guía de Android marca la capa de dominio como opcional por eso. Lo que sí conviene desde el primer día es que la presentación hable con repositorios, y no con la red.

## Coordinadores de navegación

El controlador masivo también decidía a dónde ir: después de agregar, `push` de la pantalla del carrito; después de comprar, `push` del detalle del pedido. Eso ata cada pantalla a las que vienen después, y la pantalla del producto no se puede reutilizar en otro flujo, por ejemplo en la búsqueda o en una promoción, sin arrastrar su navegación.

El **coordinador** (*coordinator*), que Soroush Khanlou propuso en 2015 para iOS, saca la navegación de las pantallas. Cada pantalla avisa lo que pasó («agregué un producto», «se creó el pedido 60234») y el coordinador decide qué pantalla mostrar. Las pantallas no se conocen entre sí. En el proyecto, `coordinador.mjs` recibe el navegador de la plataforma, con dos operaciones, `apilar` y `reemplazar`:

```
productoAgregado: () => navegador.apilar("carrito"),
// después de comprar, «atrás» no debe volver al carrito vacío
pedidoCreado: (pedidoId) => navegador.reemplazar(["catalogo", "mis-pedidos", `pedido/${pedidoId}`]),
abrirEnlace(url) { /* tiendaejemplo://pedidos/59521 → la misma pila */ },
```

*Diagrama: **El coordinador entre las pantallas.** Cinco participantes: la pantalla del producto, la del carrito, el coordinador, el navegador de la plataforma y el sistema (que entrega un enlace profundo). ① El producto avisa `productoAgregado()` al coordinador. ② El coordinador apila «carrito»: la pila es catálogo, producto/40, carrito. ③ El carrito avisa `pedidoCreado(60234)`. ④ El coordinador reemplaza la pila por catálogo, mis-pedidos, pedido/60234, para que «atrás» no vuelva al carrito vacío. ⑤ El sistema entrega `tiendaejemplo://pedidos/59521` y el coordinador arma la misma pila con el 59521. Abajo, la regla: ninguna pantalla importa a otra.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/08-patrones-moviles.html#08-diagrama-6))

Los **enlaces profundos** (*deep links*) del capítulo 6 entran por el mismo lugar: `https://www.tienda.ejemplo.com/pedidos/59521` y `tiendaejemplo://pedidos/59521` llegan al coordinador, que arma la pila completa (catálogo, «Mis pedidos», el detalle) para que el botón de volver tenga sentido. Las herramientas actuales adoptaron la idea de una navegación descrita como datos: la biblioteca Navigation de Jetpack, `NavigationStack` con una ruta en SwiftUI y el paquete go_router en Flutter. Con ellas, el coordinador es a menudo un objeto pequeño que traduce eventos del negocio a rutas.

## Inyección de dependencias en móvil (los patrones GoF están en Ingeniería de software)

Todos los patrones del capítulo comparten un gesto: el ViewModel, el presentador o el BLoC **reciben** su repositorio en el constructor, en lugar de crearlo. Es la **inyección de dependencias** (*dependency injection*, DI), y es lo que hizo posible probar cada patrón con un repositorio falso. La idea general, con el principio de inversión de dependencias y los patrones clásicos que la acompañan (Factory, Strategy, Observer), está en [Ingeniería de software](https://aaramirez.github.io/desarrollo-de-aplicaciones/05-patrones-gof.html) y en su capítulo de [patrones de comportamiento](https://aaramirez.github.io/desarrollo-de-aplicaciones/06-patrones-de-comportamiento.html). Aquí importa dónde se hace en una app.

Alguien tiene que crear las piezas y unirlas, y conviene que sea **un solo lugar**: la **raíz de composición** (*composition root*). En el proyecto es `contenedor.mjs`: según el entorno, crea el repositorio falso o el real, una sola vez para toda la app (así todas las pantallas ven el mismo carrito), y ofrece fábricas para cada pantalla.

```
export function crearContenedor({ entorno = "app", base = "" } = {}) {
  const repositorio = entorno === "pruebas"
    ? crearRepositorioFalso()
    : crearRepositorioReal({ cliente: crearCliente({ base }) });
  return {
    carritoViewModel: () => new CarritoViewModel(repositorio),
    carritoBloc: () => new CarritoBloc(repositorio),
  };
}
```

Cada plataforma tiene su manera de hacerlo a escala:

- **Android** recomienda **Hilt**, construido sobre Dagger, que genera el código de inyección al compilar a partir de anotaciones como `@HiltViewModel` e `@Inject`. Koin es la alternativa que resuelve las dependencias en tiempo de ejecución, sin generar código.
- **iOS** no trae un contenedor oficial. Lo habitual es la inyección por el inicializador, como en el fragmento de Swift (`init(repositorio:)`), y el entorno de SwiftUI (`@Environment`) para lo que necesitan muchas vistas.
- **Flutter** usa get_it como localizador de servicios, o Riverpod y Provider, que también inyectan.

> **En la práctica.** Las guías oficiales ya eligieron por el equipo buena parte de este capítulo. La guía de arquitectura de Android recomienda una capa de interfaz con ViewModel y flujo unidireccional, una capa de datos con repositorios y una capa de dominio opcional, con Hilt para unirlo todo. La guía de arquitectura de Flutter recomienda MVVM con vistas, *view models*, repositorios y servicios. Apple no publica una arquitectura oficial, y en proyectos de SwiftUI conviven MVVM con `@Observable` y TCA. En equipos que mantienen la misma app en las dos plataformas, es común nombrar igual las piezas (el mismo `CarritoViewModel` y el mismo `RepositorioCarrito` en Kotlin y en Swift) para que una persona pueda revisar el código de la otra plataforma sin perderse.

## Lo que te llevas

**MVVM, MVI y BLoC: estado único, flujo unidireccional y repositorio.** El controlador masivo mezcla la vista, la red, las reglas, el formato y la navegación, y por eso no se puede probar ni reutilizar. MVP saca la lógica a un presentador que le habla a una vista pasiva por una interfaz. MVVM invierte la relación: el ViewModel expone un estado observable y la vista se enlaza a él, sin que el ViewModel la conozca. MVI exige un solo estado inmutable, intenciones que entran y un reductor puro que calcula el estado siguiente, lo que permite retroceder en el tiempo. BLoC, en Flutter, es una caja donde entran eventos y salen estados. Detrás de la presentación, la arquitectura limpia separa dominio y datos con dependencias que apuntan hacia adentro, y el repositorio es la bisagra entre la pantalla y la base local o la API. Los coordinadores sacan la navegación de las pantallas y reciben también los enlaces profundos. Y la inyección de dependencias, en una sola raíz de composición, es lo que deja probar cada pieza con un repositorio falso. El capítulo siguiente se ocupa de los datos que no deben guardarse como el carrito: los secretos y la sesión de Renata.

## Pruébate

### Pruébate

- **¿Qué tiene de malo que el controlador llame a `fetch` con una URL fija?**
  Respuesta: Que no se le puede pasar un repositorio falso: para probarlo hay que reemplazar `fetch` para todo el proceso, y la lógica queda atada a esa pantalla y a esa red.
- **¿Cuál es la diferencia principal entre el presentador de MVP y el ViewModel de MVVM?**
  Respuesta: El presentador conoce a la vista y le dice qué mostrar por una interfaz; el ViewModel no conoce a la vista: expone un estado observable y la vista se enlaza a él.
- **¿Por qué el reductor de MVI debe ser una función pura?**
  Respuesta: Porque así el mismo estado y el mismo resultado dan siempre el mismo estado nuevo: se puede probar sin red ni pantalla y se pueden repetir o revisar los estados del historial.
- **En BLoC, ¿qué entra y qué sale?**
  Respuesta: Entran eventos (lo que pasó en la pantalla, con `add`) y salen estados (lo que se dibuja, por un flujo que la vista escucha con `BlocBuilder`).
- **¿Por qué el coordinador reemplaza la pila después de crear el pedido 60234, en lugar de apilar el detalle?**
  Respuesta: Para que el botón de volver no lleve al carrito vacío: la pila queda catálogo, «Mis pedidos» y el detalle del pedido.
- **¿Qué es la raíz de composición y por qué conviene que sea una sola?**
  Respuesta: Es el único lugar que crea las piezas y las une; si es uno solo, cambiar el repositorio falso por el real (o compartir una sola instancia) se hace en un lugar y ninguna pantalla se entera.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el patrón VIPER y por qué se popularizó en apps de iOS grandes?
   Pista: busca «VIPER architecture iOS».
2. ¿Qué es `SavedStateHandle` y qué problema resuelve que el `ViewModel` de Android no resuelve solo?
   Pista: busca «SavedStateHandle process death».
3. ¿Cómo funciona por dentro la macro `@Observable` de Swift y qué la diferencia de `ObservableObject` con `@Published`?
   Pista: busca «Observation framework Swift macro withObservationTracking».
4. ¿Qué son los transformadores de eventos `droppable()` y `restartable()` de `bloc_concurrency` y en qué pantalla usarías cada uno?
   Pista: busca «bloc_concurrency restartable droppable».
5. ¿Qué diferencia hay entre un localizador de servicios (*service locator*) y la inyección de dependencias, y por qué algunos consideran al primero un antipatrón?
   Pista: busca «Service Locator is an anti-pattern».

## Para saber más

### Para saber más

- [Guide to app architecture](https://developer.android.com/topic/architecture) · la guía de Android: capas de interfaz, dominio y datos, flujo unidireccional y repositorios, en inglés
- [Guide to app architecture (Flutter)](https://docs.flutter.dev/app-architecture/guide) · la guía de Flutter con MVVM, view models, repositorios y servicios, en inglés
- [Bloc library](https://bloclibrary.dev/) · la documentación de bloc, flutter_bloc y bloc_test, en inglés
- [The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) · el artículo de 2012 de Robert C. Martin, en inglés
- [The Coordinator](https://khanlou.com/2015/01/the-coordinator/) · el artículo de 2015 de Soroush Khanlou que propuso los coordinadores, en inglés
- [Passive View](https://martinfowler.com/eaaDev/PassiveScreen.html) · la vista pasiva descrita por Martin Fowler, en inglés

---

# Seguridad móvil

*La app de Tienda Ejemplo vive en el teléfono de Renata, y ese teléfono puede perderse, prestarse o caer en una red Wi-Fi que no es lo que parece. Este capítulo recorre lo que alguien puede ver con el teléfono o con el paquete de la app en la mano, dónde se guardan los tokens (Keychain y Keystore), cómo inicia sesión la app con OAuth y PKCE sin tocar la clave de Renata, qué resuelve y qué rompe el pinning de certificados, por qué un secreto dentro del paquete ya no es secreto, qué tanto ayudan la ofuscación y la detección de root, y cómo ordena todo eso el estándar OWASP MASVS.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aplicaciones-moviles/09-seguridad-movil.html.

## El teléfono en manos de otro: lo que un atacante puede ver

Esteban Arango ya tiene la app de Tienda Ejemplo funcionando: Renata Ortiz ve el catálogo, arma el carrito sin señal, compra y recibe el aviso «Tu pedido 59521 salió». Antes de publicar la versión 2.4.0, Esteban se hace la pregunta que separa una demo de una app de verdad: **¿qué pasa si el teléfono, la red o el paquete de la app están en manos de otra persona?**

> **Imagínalo así.** Una app en el teléfono de un cliente se parece a un folleto que una tienda reparte en la calle, no a la caja fuerte del local. El folleto puede llevar la dirección, los horarios y un cupón, pero nunca la combinación de la caja fuerte: una vez repartido, cualquiera lo puede leer con lupa, fotocopiar o alterar. Lo valioso se queda en el local, detrás del mostrador, donde la tienda decide a quién atiende.

El paquete de la app se instala una vez y queda a merced de quien tenga el aparato. Por eso la seguridad móvil empieza por imaginar a cuatro personas:

1. **Quien encuentra el teléfono** perdido o desbloqueado. Puede abrir la app si la sesión sigue abierta, y si conecta el teléfono a una computadora puede intentar leer los archivos que la app dejó sin proteger.
2. **Quien comparte la red**. En el Wi-Fi de un café o de un aeropuerto, alguien puede ponerse en medio del tráfico. Es el **ataque de intermediario** (*man-in-the-middle*, MITM): el atacante se hace pasar por el servidor ante la app y por la app ante el servidor.
3. **Quien descarga la app de la tienda**. Cualquiera puede bajar el paquete, descomprimirlo y leer lo que trae: textos, configuración, el código compilado y, si el desarrollador se descuidó, claves.
4. **El propio dueño del teléfono**, si quiere saltarse las reglas: pagar menos, ver pedidos ajenos o usar funciones de pago gratis. Con un teléfono con **root** (Android) o con **jailbreak** (iOS), es decir, con los permisos de administrador del sistema abiertos, puede cambiar lo que la app hace mientras corre.

A ese conjunto de puertas por donde alguien puede entrar se le llama **superficie de ataque** (*attack surface*).

*Diagrama: **La superficie de ataque de la app en el teléfono.** En el centro, el teléfono de Renata con la app de Tienda Ejemplo, dividido en tres capas: el paquete instalado (código, recursos y configuración), los datos que la app guarda (preferencias, base local, archivos, el token) y lo que viaja por la red hacia la API de pedidos. Alrededor, las cuatro personas con una flecha a la capa que alcanzan: quien encuentra el teléfono llega a los datos guardados; quien comparte el Wi-Fi llega al tráfico; quien descarga la app de la tienda llega al paquete; el dueño con root o jailbreak llega a las tres y además a la memoria de la app mientras corre. Abajo, a la derecha y en verde, la API y la Pasarela Ejemplo, fuera del teléfono: lo único que la app no controla y que por eso puede decidir de verdad.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/09-seguridad-movil.html#09-diagrama-1))

La conclusión de este recorrido se repite en todo el capítulo: **el servidor es el único lugar donde una regla se cumple de verdad**. La app puede ocultar el botón «Cancelar pedido» cuando el pedido ya salió, pero quien decide si se cancela es la API, que responde `409` con `pedido-no-cancelable`, como diseñó Diego Paz en [Backend y APIs](https://aaramirez.github.io/backend/18-seguridad-de-apis.html). La app protege lo que puede (los datos de Renata en su teléfono y su conexión) y no confía en sí misma para lo demás.

## Almacenamiento seguro: Keychain y Keystore

Para no pedirle la clave a Renata cada vez que abre la app, la app guarda un **token de acceso** (*access token*), el permiso de vida corta que la API acepta, y a veces un **token de refresco** (*refresh token*), que sirve para conseguir uno nuevo. Quien tenga esos tokens es Renata a los ojos de la API, hasta que venzan. ¿Dónde los guarda la app?

El primer impulso es usar el almacenamiento más cómodo: `UserDefaults` en iOS, `SharedPreferences` o DataStore en Android, `localStorage` en una PWA. Los tres guardan texto en un archivo dentro de la carpeta privada de la app. El sistema impide que otras apps lo lean, pero no lo cifra aparte: con una copia de respaldo del teléfono, un teléfono con root o una herramienta de depuración conectada, ese archivo se lee como texto. Sirven para preferencias (el tema oscuro, el último filtro de pedidos), no para credenciales.

Cada plataforma trae un lugar hecho para secretos:

- **Keychain** (llavero), en iOS. Es un almacén cifrado que administra el sistema, con su clave protegida por el hardware del teléfono, el **Secure Enclave** (enclave seguro), un procesador aparte que guarda claves y nunca las entrega. Cada elemento lleva una regla de cuándo se puede leer. La más usada para tokens es `kSecAttrAccessibleWhenUnlockedThisDeviceOnly`: solo con el teléfono desbloqueado y sin pasar a otro teléfono en un respaldo.
- **Android Keystore** (almacén de claves de Android). No guarda los datos, guarda **claves criptográficas** que no se pueden sacar del sistema: la app le pide «cifra esto» o «firma esto» y el Keystore lo hace sin mostrar la clave. En los teléfonos que lo tienen, la clave vive en hardware aparte (el entorno de ejecución confiable o el chip StrongBox). El token se guarda cifrado con esa clave en un archivo común.

Durante años, la biblioteca Jetpack Security (`security-crypto`, con `EncryptedSharedPreferences`) fue la forma corta de hacer eso en Android. Desde la versión 1.1.0-alpha07, de abril de 2025, Google marcó todas sus API como obsoletas y recomienda usar directamente el Keystore y las API de la plataforma; vas a encontrarla en proyectos existentes, pero no conviene empezar uno nuevo con ella.

*Diagrama: **Dónde guardar cada dato de la app.** Una tabla de tres filas y dos columnas, iOS y Android. Fila de preferencias (tema, último filtro): `UserDefaults` y DataStore o `SharedPreferences`, en gris, «texto en la carpeta de la app». Fila de datos de trabajo (el catálogo, la cola de cambios del capítulo 7): SQLite, Core Data o Room, en gris, «se cifra con la protección de archivos del sistema». Fila de secretos (el token de acceso y el de refresco), en verde: Keychain con `WhenUnlockedThisDeviceOnly` y Keystore con el token cifrado por una clave que no sale del hardware. A la derecha de la última fila, un candado y la nota: «se puede exigir la huella o la cara para usarla». Abajo, en naranja, lo que no va en ninguna fila: la clave de Renata (nunca se guarda) y las claves de la Pasarela Ejemplo (viven en el servidor).* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/09-seguridad-movil.html#09-diagrama-2))

Tres reglas completan el cuadro: **no guardar lo que no hace falta** (nunca la clave de Renata, solo tokens que vencen); **borrar al cerrar sesión**, del almacén y de la memoria, y pedir al servidor que anule el token de refresco; y cuidar las fugas laterales, como un token impreso en el registro de depuración (*log*) o la captura de la pantalla de pago en la lista de apps recientes. Cómo se cifra un archivo por dentro, qué es AES y cómo se maneja una clave son temas de [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html).

## Iniciar sesión desde la app: OAuth con PKCE y biometría (OAuth y JWT a fondo están en Backend y APIs)

La versión 2.3.1 de la app tenía una pantalla con dos campos, usuario y clave, que mandaba a la API con el flujo de contraseña de OAuth (el `grant_type=password` que usa el panel de «Frontend»). Funciona, pero tiene dos problemas: la app ve la clave de Renata, y ese flujo está desaconsejado para cualquier cliente. La versión 2.4.0 lo cambia por el que recomienda la norma.

Qué son **OAuth 2.0**, los tokens portadores y los **JWT** (*JSON Web Token*), y cómo los valida la API del lado del servidor, está explicado a fondo en [Backend y APIs, cap. 11 «Autenticación y autorización»](https://aaramirez.github.io/backend/11-autenticacion.html), con su propio laboratorio del flujo. Aquí interesa lo que cambia cuando el cliente es una app.

Una app es un **cliente público** (*public client*): no puede guardar un `client_secret`, porque cualquiera que descargue el paquete lo leería. Y el código de autorización vuelve a la app por una dirección que el sistema operativo entrega a quien la haya registrado; en Android y en iOS, otra app maliciosa puede registrar el mismo esquema propio y recibir el código. Ese es el ataque para el que se inventó **PKCE** (*Proof Key for Code Exchange*, prueba de clave para el canje del código), el [RFC 7636](https://www.rfc-editor.org/rfc/rfc7636) de 2015.

> **Imagínalo así.** PKCE funciona como el talón de un guardarropa. Al dejar el abrigo, te dan un número; pero tú, además, rompes un boleto en dos y dejas una mitad pegada al abrigo. Si alguien te roba el número, al presentarlo le piden la otra mitad del boleto, que nunca soltaste. El número es el código de autorización; la mitad que guardaste es el verificador.

La app genera en memoria el **verificador** (`code_verifier`), de 43 a 128 caracteres al azar, y manda a `/authorize` solo su huella, el **reto** (`code_challenge`, su SHA-256 en Base64URL). Al canjear el código manda el verificador, y el servidor comprueba que su SHA-256 sea el reto guardado. Lo propio de una app es dónde se inicia sesión: en el **navegador del sistema**, no en una vista web dentro de la app, como pide el [RFC 8252](https://www.rfc-editor.org/rfc/rfc8252) (2017), la guía de OAuth para apps nativas. Con `ASWebAuthenticationSession` en iOS y con Custom Tabs en Android, la app nunca toca la clave de Renata, y Renata ve la barra de direcciones de su navegador.

*Diagrama: **OAuth con PKCE desde la app de Tienda Ejemplo.** Cinco participantes con sus líneas de vida: la app, el navegador del sistema, el servidor de autorización, una app intrusa y la API de pedidos. ① La app genera `code_verifier` y calcula `code_challenge = BASE64URL(SHA256(v))`. ② Abre el navegador del sistema en `/authorize` con el reto, `S256` y `state`. ③ Renata inicia sesión en la página del servidor. ④ `302` a `com.ejemplo.tienda:/oauth/callback?code=…&state=…`. ⑤ El sistema entrega el código; en naranja, la app intrusa que registró el mismo esquema también lo recibe e intenta `POST /token` con un verificador inventado: `400 invalid_grant`. ⑥ La app hace `POST /token` con el código y su verificador: `200` con `access_token`. ⑦ `GET /api/v1/pedidos/59521` con `Authorization: Bearer`: `200`. A la derecha, las fases: el canal del navegador (② a ⑤, donde solo viaja el reto) y el canal directo (⑥ y ⑦, donde viaja el verificador).* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/09-seguridad-movil.html#09-diagrama-3))

El proyecto del curso trae las dos mitades. `pkce.mjs` genera el verificador y el reto, y su prueba usa el **vector de prueba** del apéndice B de [RFC 7636](https://www.rfc-editor.org/rfc/rfc7636): los 32 bytes que publica la norma deben dar el verificador `dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk` y el reto `E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM`. Si tu código da otra cosa, está mal, aunque «parezca funcionar».

```
import { createHash, randomBytes } from "node:crypto";

export const generarVerificador = () => randomBytes(32).toString("base64url");   // 43 caracteres
export const calcularReto = (verificador) =>
  createHash("sha256").update(verificador, "ascii").digest("base64url");          // método S256
```

La API compartida del curso no tiene la ruta `/authorize`: solo trae el flujo de contraseña. Por eso la carpeta del capítulo trae su propio **servidor de autorización** (*authorization server*), `servidor-autorizacion.mjs`, en otro puerto (8010 si no se dice otro). Exige PKCE, acepta solo direcciones de regreso registradas, da códigos que duran 60 segundos y sirven una vez, y emite tokens con el mismo formato que la API ya valida. Es la regla de los lineamientos de referencia: uno emite, los demás validan.

### Práctica (en la terminal): El flujo con PKCE de punta a punta, con una app intrusa

Vas a correr las pruebas de PKCE con el vector de la norma, levantar el servidor de autorización y la API, y recorrer el flujo como lo haría la app. Necesitas Node 22.18 o más nuevo y tres terminales; el proyecto no tiene dependencias, así que no hace falta `npm install`. En la primera:

```
# Windows (PowerShell)
curl.exe -L -o tienda-movil.zip https://aaramirez.github.io/aplicaciones-moviles/tienda-movil.zip
tar -xf tienda-movil.zip
cd tienda-movil
node --test cap09_seguridad_movil/pkce.test.mjs
node cap09_seguridad_movil/servidor-autorizacion.mjs

# macOS y Linux
curl -L -o tienda-movil.zip https://aaramirez.github.io/aplicaciones-moviles/tienda-movil.zip
unzip tienda-movil.zip
cd tienda-movil
node --test cap09_seguridad_movil/pkce.test.mjs
node cap09_seguridad_movil/servidor-autorizacion.mjs
```

En la segunda terminal, desde `tienda-movil`, levanta la API; en la tercera, corre la app simulada:

```
npm run api
node cap09_seguridad_movil/cliente-app.mjs
```

1. Lee los ocho pasos que imprime `cliente-app.mjs` y ubica cada uno en el diagrama.
2. Copia la URL del paso 2, ábrela en Chrome con las herramientas de desarrollador en la pestaña Red (*Network*), escribe la clave `clave-de-ejemplo` y mira la respuesta del `POST /authorize`.
3. Detén los dos servidores con Ctrl+C.

**Qué observar:** las pruebas terminan con `pass 5`: los 32 bytes de la norma dan exactamente su verificador y su reto. En el paso 5, la app intrusa recibe `400` con `invalid_grant` y «El code_verifier no corresponde al code_challenge de este código»; en el 6, la app legítima recibe `200`, `token_type Bearer`, `expires_in 300`; en el 7, el mismo código ya no sirve; y en el 8, la API responde `200` con el pedido 59521, `entregado`, por 173.70 USD, porque acepta el token que firmó el servidor de autorización. En Chrome, el `POST /authorize` responde `302` con `Location: com.ejemplo.tienda:/oauth/callback?code=…`: Chrome no conoce ese esquema y no hace nada, pero en un teléfono el sistema se lo entregaría a la app que lo registró, y por eso hace falta PKCE.

### La biometría: desbloquear, no autenticar

Con el token guardado, la versión 2.4.0 agrega «Entrar con tu huella o tu cara». Conviene entender qué hace de verdad la **biometría** (*biometrics*). El sensor de huella o la cámara de Face ID no le dicen nada al servidor: el sistema operativo compara el dedo o la cara con lo que guardó en el hardware y responde a la app «sí» o «no». En iOS, con el marco `LocalAuthentication`; en Android, con `BiometricPrompt` de la biblioteca `androidx.biometric`.

Un «sí» suelto se puede falsificar en un teléfono con root o con jailbreak. Por eso la forma correcta no es preguntar y luego leer el token, sino **atar el token a la biometría**: guardarlo en el Keychain con una regla de control de acceso que exija la biometría actual, o cifrarlo con una clave del Keystore que solo se libera después de un `BiometricPrompt` exitoso. Así, sin la huella, el token no se puede descifrar, diga lo que diga el código de la app. La biometría desbloquea un secreto que ya está en el teléfono; quien autentica a Renata ante la API sigue siendo el token que emitió el servidor.

## *Pinning* de certificados

Cuando la app habla con `https://www.tienda.ejemplo.com`, la conexión va cifrada con **TLS** (*Transport Layer Security*, seguridad de la capa de transporte). El servidor presenta un **certificado**, un documento firmado que dice «esta clave pública es de www.tienda.ejemplo.com», y el teléfono lo acepta si la firma viene de alguna de las **autoridades de certificación** (*certificate authorities*, CA) que el sistema trae de fábrica, que son decenas.

Ese esquema tiene dos grietas. Si una de esas autoridades emite por error, o por un ataque, un certificado falso para el dominio de la tienda, el teléfono lo acepta. Y si el usuario instala en su teléfono una CA propia (lo que hacen las herramientas de inspección de tráfico, y lo que un atacante puede convencer a alguien de hacer), el teléfono también podría aceptarla.

Android ya cerró la segunda grieta por defecto: desde Android 7.0 (API 24), las apps que apuntan a esa versión o más nuevas confían solo en las CA del sistema, no en las que agrega el usuario. iOS exige un paso explícito en Ajustes para confiar en una CA instalada a mano.

El **pinning de certificados** (*certificate pinning*, fijación de certificados) cierra la primera grieta: la app lleva anotada la huella de la clave pública que espera del servidor, y rechaza la conexión si el certificado no la trae, aunque lo haya firmado una autoridad válida. La huella habitual es el **pin de SPKI**: el SHA-256 de la parte del certificado con la clave pública (*SubjectPublicKeyInfo*), en Base64. Se fija la clave y no el certificado entero porque el certificado se renueva cada pocos meses y la clave puede seguir siendo la misma.

> **Imagínalo así.** Es como recibir a un técnico en casa. Sin pinning, basta con que traiga un carnet de cualquier empresa reconocida. Con pinning, la empresa te dio por adelantado la foto del técnico que va a ir: si llega otro, aunque su carnet sea auténtico, no le abres.

En las dos plataformas, el pinning se declara en la configuración, sin escribir código de red. En iOS 14 o más nuevo, con la clave `NSPinnedDomains` de App Transport Security en el `Info.plist`:

```
<key>NSPinnedDomains</key>
<dict>
    <key>tienda.ejemplo.com</key>
    <dict>
        <key>NSIncludesSubdomains</key>
        <true/>
        <key>NSPinnedLeafIdentities</key>
        <array>
            <dict>
                <key>SPKI-SHA256-BASE64</key>
                <string>pm3dyK2BNOj2xj91JyvbpIECJhJJ9syZKb29Kjq/8PE=</string>
            </dict>
            <dict>
                <key>SPKI-SHA256-BASE64</key>
                <string>ft6e0RdVJgyjNtxjcNdGZOq9SXcBoFDqv1mk+rWh+/8=</string>
            </dict>
        </array>
    </dict>
</dict>
```

`NSPinnedLeafIdentities` fija la clave del certificado del servidor; `NSPinnedCAIdentities`, la de una autoridad o una intermedia. Si se ponen las dos, la documentación de Apple dice que ATS exige que coincidan ambas. En Android, con la **Network Security Config** (configuración de seguridad de red), un XML en `res/xml/` que el manifiesto activa con `android:networkSecurityConfig`:

```
<network-security-config>
    <domain-config>
        <domain includeSubdomains="true">tienda.ejemplo.com</domain>
        <pin-set>
            <pin digest="SHA-256">pm3dyK2BNOj2xj91JyvbpIECJhJJ9syZKb29Kjq/8PE=</pin>
            
            <pin digest="SHA-256">ft6e0RdVJgyjNtxjcNdGZOq9SXcBoFDqv1mk+rWh+/8=</pin>
        </pin-set>
    </domain-config>
</network-security-config>
```

Los dos pines de esos fragmentos son de verdad: son las huellas de dos claves públicas de ejemplo que trae el proyecto en `cap09_seguridad_movil/configuracion/`, y los calcula `calcular-pin.mjs`. Los archivos completos están en esa misma carpeta.

*Diagrama: **Tres conexiones de la app y qué decide el pinning.** Tres franjas horizontales, cada una con el teléfono a la izquierda y el servidor de la tienda a la derecha. Arriba, la red de la casa: el servidor presenta su certificado con la clave «actual», el pin coincide y la conexión sigue (verde). En el medio, el Wi-Fi de un café con un intermediario: el intermediario presenta un certificado para `www.tienda.ejemplo.com` firmado por una CA que el teléfono acepta; sin pinning, la cadena es válida y el intermediario lee el token (naranja); con pinning, la huella de su clave no está en la lista y la app corta (verde). Abajo, la rotación: la tienda cambia su certificado por uno con la clave «de respaldo»; con el pin de respaldo en la lista, la app sigue; sin él, la app deja de conectarse hasta que se publique una versión nueva (naranja).* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/09-seguridad-movil.html#09-diagrama-4))

La franja de abajo es la letra chica del pinning. La documentación de Android lo dice: hay que incluir siempre una clave de respaldo, porque si el servidor cambia de clave o de autoridad y la app no tiene ese pin, la única forma de recuperar la conexión es publicar una actualización. Y una actualización tarda días en llegar a todos (el capítulo 10 lo cuenta), mientras la app no funciona. Android permite poner fecha de vencimiento a los pines para evitarlo, a costa de que, vencidos, dejen de proteger. Por eso muchos equipos fijan la clave de su autoridad intermedia en lugar de la del servidor, o deciden no fijar y confiar en la validación normal más la **transparencia de certificados** (*Certificate Transparency*), los registros públicos donde toda autoridad publica lo que emite y que Android activa de fábrica para las apps que apuntan a Android 17. El pinning es una decisión con costo, no un interruptor que siempre conviene encender.

> **Laboratorio interactivo: Un ataque de intermediario con y sin *pinning* de certificados**
>
> Elige la red del teléfono (la casa o el Wi-Fi de un café con un intermediario), si el usuario instaló la CA del intermediario, la configuración de la app (sin pinning, con un pin o con un pin y su respaldo) y la versión de Android, y pide el pedido 59521. Mira en el teléfono simulado qué ve Renata, y en el panel del intermediario qué alcanza a leer. Después rota el certificado de la tienda a la clave de respaldo y vuelve a pedirlo. Todo es simulado: no hay red de verdad.
>
> Todo es simulado: no se abre ninguna conexión. La lógica sigue las reglas de Android (Network Security Config) y las de pinning de iOS; el intermediario es ficticio.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-moviles/09-seguridad-movil.html#09-lab-2

## Secretos en el código y el tráfico que se puede leer

La versión 2.3.1 de la app cobraba directamente a la **Pasarela Ejemplo** desde el teléfono. Para eso, Esteban había puesto dentro de la app la clave de la pasarela, y en la configuración, «por si acaso», el secreto con que el servidor firma los tokens. Pensaba que, como el paquete está compilado y el código minificado, nadie lo vería.

Un paquete de app no es una caja cerrada. Un **APK** (Android) o un **IPA** (iOS) es un archivo comprimido, con el mismo formato de un zip, y dentro van los recursos, los archivos de configuración y el código: en Android, el bytecode DEX, que una herramienta pública convierte otra vez en algo parecido al código fuente; en una app de React Native o en una híbrida, un archivo JavaScript que se lee con cualquier editor. **Minificar** (*minify*), quitar espacios y acortar nombres, hace el código feo, pero no lo esconde.

La carpeta `cap09_seguridad_movil/paquete-app/` simula lo que queda al descomprimir el paquete de la versión 2.3.1: un manifiesto, un `bundle.js` minificado en una sola línea, un `config.json` y los textos de la interfaz. Y `buscar-secretos.mjs` hace lo que haría cualquiera: buscar cadenas. Usa tres reglas, de la más segura a la más dudosa: formatos conocidos (las claves de la Pasarela Ejemplo empiezan con `pe_live_` o `pe_test_`, un JWT empieza con `eyJ`), campos con nombre de secreto y un valor largo, y cadenas que parecen azar, medidas con su **entropía** (*entropy*), los bits de sorpresa por carácter.

> **Laboratorio interactivo: Abre un paquete de app simulado y encuentra el secreto que el desarrollador dejó dentro**
>
> Abre los archivos del paquete de la versión 2.3.1 de la app de Tienda Ejemplo, busca cadenas como lo haría cualquiera (`pe_live`, `secreto`, `eyJ` o «cadenas al azar») y mira qué aparece y en qué línea. Decide cuáles hallazgos son secretos y cuáles son datos públicos. Después aplica el arreglo de la versión 2.4.0 (el pago pasa por el servidor) y vuelve a buscar. El paquete es simulado y sus claves son falsas; es el mismo de la carpeta del capítulo.
>
> Un paquete simulado: son los archivos de texto que quedan al descomprimir la versión de la app (los mismos de `cap09_seguridad_movil/paquete-app/`). Las claves son falsas.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-moviles/09-seguridad-movil.html#09-lab-1

### Práctica (en la terminal): Busca los secretos del paquete 2.3.1 y calcula los pines

Vas a correr el buscador de cadenas sobre el paquete simulado, sus pruebas, y el cálculo de los pines de la configuración. Desde la carpeta `tienda-movil`:

```
node cap09_seguridad_movil/buscar-secretos.mjs
node --test cap09_seguridad_movil/buscar-secretos.test.mjs
node cap09_seguridad_movil/calcular-pin.mjs cap09_seguridad_movil/configuracion/api-actual.pub.pem cap09_seguridad_movil/configuracion/api-respaldo.pub.pem
```

1. Abre `cap09_seguridad_movil/paquete-app/assets/bundle.js` en tu editor y busca a mano la clave que encontró el programa.
2. Compara los dos pines que imprime la tercera línea con los de `configuracion/network_security_config.xml` y `configuracion/Info.plist.fragmento.xml`.

**Qué observar:** el buscador imprime dos hallazgos, `assets/bundle.js:1:228 [formato conocido] clave de la Pasarela Ejemplo: pe_live_…c8f3` y `assets/config.json:1:175 [nombre sospechoso] … secreto-…cion`, y termina con código de salida 1, el que detendría un pipeline. No marca `tienda-movil` ni la URL de la API, que son públicas, ni el texto «¿Olvidaste tu clave?». Las pruebas terminan con `pass 4`. Los pines son `pm3dyK2B…` y `ft6e0RdV…`, los mismos de los dos archivos de configuración.

¿Qué se hace con un secreto encontrado? Moverlo y anularlo. La versión 2.4.0 ya no cobra desde el teléfono: la app llama a `POST /api/v1/pedidos/60234/pagos` en la API de Diego, como en el pago con `202 Accepted` de [Backend y APIs](https://aaramirez.github.io/backend/17-asincronas-y-webhooks.html), y es el servidor el que guarda la clave de la pasarela y le pide el cobro. Pero borrar la clave del código no basta: la 2.3.1 ya está instalada en miles de teléfonos y cualquiera pudo copiarla. Hay que **rotarla** (pedirle a la pasarela una nueva y anular la vieja), y entonces las versiones viejas dejan de poder pagar. El capítulo 10 resuelve eso con una actualización obligatoria.

*Diagrama: **El secreto se mueve al servidor.** Dos filas. Arriba, la versión 2.3.1: el teléfono con la app, que lleva dentro la clave `pe_live_…` (en naranja), habla directo con la Pasarela Ejemplo; una lupa sobre el paquete muestra que cualquiera que lo descargue la lee. Abajo, la versión 2.4.0: la app solo lleva el `client_id` público y el token de Renata en el Keychain o el Keystore; llama a `POST /api/v1/pedidos/60234/pagos` en la API de pedidos, que guarda la clave nueva de la pasarela en su gestor de secretos y pide el cobro `PE-7F3A21`. Una franja vertical separa «el teléfono, que no es tuyo» de «el servidor, que sí lo es».* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/09-seguridad-movil.html#09-diagrama-5))

Algunas claves sí están hechas para ir en el cliente, como la de un servicio de mapas, que el proveedor restringe al identificador y a la firma de la app. Todo lo demás pasa por el servidor.

El tráfico cifrado también se puede leer si quien lo mira es el dueño del teléfono: con una herramienta de inspección y su CA instalada en un teléfono de pruebas, el desarrollador ve cada petición de su propia app (el `debug-overrides` de la Network Security Config existe para eso, solo en compilaciones de depuración). Lo que la app manda, un precio o un `clienteId`, lo puede cambiar quien controla el teléfono; por eso la API calcula el total a partir de los productos y no confía en el que manda la app.

## Ofuscación, detección de *root* y *jailbreak*, y sus límites

Si el código se puede leer, ¿se puede hacer difícil de leer? Eso es la **ofuscación** (*obfuscation*): transformar el código para que siga funcionando igual pero cueste entenderlo. En Android, la herramienta incluida es **R8**, que al compilar la versión de publicación reduce el código (*shrinking*), quita lo que no se usa y cambia los nombres de clases y métodos por letras sueltas; se activa con `isMinifyEnabled = true` en el archivo de Gradle. En iOS, el código Swift se compila a código de máquina, más difícil de leer que el bytecode, y existen herramientas comerciales de ofuscación para ambas plataformas.

La ofuscación tiene un límite claro: **demora, no impide**. Una cadena como `pe_live_…` sigue en el paquete aunque las clases se llamen `a`, `b` y `c`, porque el programa la necesita para mandarla; partirla o codificarla en Base64 solo obliga a mirar la memoria mientras la app corre.

Algo parecido pasa con la **detección de root y de jailbreak**: la app revisa señales de un teléfono con los permisos de administrador abiertos (archivos que no deberían existir, apps de administración conocidas, un sistema modificado) y se niega a funcionar o avisa. Es útil como una capa más en apps de banca o de pagos, pero quien tiene el control del teléfono también puede modificar la app para que la revisión siempre diga «todo bien».

Por eso las plataformas ofrecen algo más fuerte: la **atestación** (*attestation*), en la que el sistema, con ayuda del hardware, firma una declaración que **el servidor** verifica. En Android, la **Play Integrity API** dice si la app es la original instalada desde Google Play y si el dispositivo pasa las revisiones de integridad; en iOS, **App Attest** (del marco DeviceCheck) prueba que la petición viene de una copia legítima de la app en un dispositivo Apple real. La diferencia con la detección dentro de la app es dónde se decide: la firma la revisa la API, y la API puede negarse a crear el pedido.

> **Un caso real.** **Una tienda en línea de la región y su cupón infinito.** Una tienda lanza un descuento de bienvenida de un solo uso, y la app guarda en sus preferencias «cupón usado» y oculta el botón. Alguien descubre que al borrar los datos de la app el botón vuelve, y la receta circula en un foro. La ofuscación y la detección de root bajan el abuso, pero no lo detienen. Lo detiene una línea en el servidor: el cupón queda atado a la cuenta y la API rechaza el segundo canje con un `409`. Cada regla de negocio que vive solo en el teléfono es una sugerencia.

## OWASP MASVS y MASTG (el cifrado y la privacidad están en Protección de datos)

Hasta aquí, el capítulo fue una lista de cuidados. ¿Cómo sabe un equipo si se le olvidó alguno? Para eso existe un estándar. La fundación **OWASP** (*Open Worldwide Application Security Project*), la misma del OWASP Top 10 de la web, mantiene el proyecto **MAS** (*Mobile Application Security*), con tres piezas:

- **MASVS** (*Mobile Application Security Verification Standard*, estándar de verificación de seguridad de aplicaciones móviles): **qué** debe cumplir una app. La versión vigente es la 2.1.0, publicada en enero de 2024. Tiene 24 controles en ocho grupos.
- **MASTG** (*Mobile Application Security Testing Guide*, guía de pruebas de seguridad de aplicaciones móviles): **cómo** comprobar cada control, con pruebas para Android y para iOS, técnicas, herramientas y demostraciones.
- **MASWE** (*Mobile Application Security Weakness Enumeration*): el catálogo de **debilidades** concretas que une a los dos, por ejemplo «MASWE-0028: fijación de identidad insegura».

Los ocho grupos de MASVS ordenan todo lo que vio el capítulo:

| Grupo | De qué trata | Dónde aparece en el capítulo |
|---|---|---|
| MASVS-STORAGE | Los datos sensibles guardados en el teléfono | Keychain y Keystore, las fugas laterales |
| MASVS-CRYPTO | El uso correcto de la criptografía | Claves que no salen del hardware (el cifrado, en Protección de datos) |
| MASVS-AUTH | La autenticación y la autorización | OAuth con PKCE, la biometría atada a una clave |
| MASVS-NETWORK | Las comunicaciones seguras | TLS, el pinning y su rotación |
| MASVS-PLATFORM | La relación con el sistema y con otras apps | El esquema de regreso que otra app puede registrar |
| MASVS-CODE | El código, sus dependencias y su actualización | El secreto en el paquete, la versión mínima del capítulo 10 |
| MASVS-RESILIENCE | La resistencia a la ingeniería inversa y a la manipulación | Ofuscación, root, jailbreak y atestación |
| MASVS-PRIVACY | La privacidad del usuario | Pedir solo lo necesario (la privacidad, en Protección de datos) |

*Diagrama: **MASVS, MASTG y MASWE: qué, cómo y qué falla.** A la izquierda, los ocho grupos de MASVS 2.1.0 como ocho bloques apilados, de STORAGE a PRIVACY. En el centro, una flecha hacia MASWE, con un ejemplo por grupo resaltado: MASWE-0028, «fijación de identidad insegura», colgando de NETWORK. A la derecha, MASTG con las pruebas que comprueban cada debilidad, separadas en Android e iOS. Abajo, la línea que recorre el equipo de Tienda Ejemplo antes de publicar: elegir los controles que aplican, correr las pruebas de MASTG sobre la app propia y anotar lo que queda pendiente.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/09-seguridad-movil.html#09-diagrama-6))

MASVS no exige cumplir los 24 controles en todas las apps. El proyecto recomienda partir de un **modelo de amenazas** (*threat model*) y, cuando no se puede hacer uno a medida, ofrece cuatro **perfiles de prueba** (*testing profiles*) de base: L1 y L2 para la seguridad, R para la resistencia y P para la privacidad, para que cada equipo elija según el riesgo. Un juego sin cuentas y una app de banca no necesitan lo mismo. La app de Tienda Ejemplo maneja cuentas y pagos, así que Esteban toma los grupos STORAGE, AUTH, NETWORK, PLATFORM y CODE como obligatorios, y de RESILIENCE adopta la atestación en la creación de pedidos y la ofuscación de R8.

Las técnicas de MASTG sirven para revisar **tu propia app**, en tu entorno de pruebas; probar las de otros sin permiso no es una práctica de este curso. Los ataques en sí, con sus herramientas, son tema de [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/temario.html); el cifrado y el tratamiento de los datos personales, de [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html).

> **En la práctica.** **La revisión de seguridad antes de cada versión.** En el equipo de Tienda Ejemplo son tres pasos. En la integración continua, el buscador de secretos revisa el paquete compilado y detiene la publicación si encuentra algo. Antes de enviar a la tienda, Esteban recorre los controles de MASVS que eligió el equipo. Y dos veces al año, alguien de fuera prueba la app con las guías de MASTG, contra el entorno de pruebas y nunca contra producción. Lo que se encuentra se vuelve una prueba automática.

## Lo que te llevas

**No confiar en el dispositivo: los secretos y las reglas viven en el servidor.** El teléfono de Renata puede perderse, conectarse a una red con un intermediario o caer en manos de alguien con root, y el paquete de la app lo descarga cualquiera. Por eso los tokens van al Keychain o al Keystore, que guardan con ayuda del hardware, y no a las preferencias. La app inicia sesión con OAuth y PKCE en el navegador del sistema: nunca ve la clave, y un código interceptado no sirve sin el verificador, como prueba el vector de [RFC 7636](https://www.rfc-editor.org/rfc/rfc7636). La biometría desbloquea un token guardado, no reemplaza al servidor. El pinning fija la clave pública que se espera y frena a un intermediario con un certificado válido, pero sin un pin de respaldo una rotación deja la app sin conexión. Ningún secreto sobrevive dentro del paquete: minificar u ofuscar demora, no esconde; lo que se encontró se mueve al servidor y se rota. La detección de root es una capa más, y la atestación funciona porque la decide la API. MASVS 2.1.0 ordena todo en ocho grupos, MASTG dice cómo probarlo en la app propia. En el capítulo siguiente, la versión 2.4.0, ya sin secretos, pasa por las pruebas y llega a la tienda.

## Pruébate

### Pruébate

- **¿Por qué una app no puede usar un `client_secret` en el flujo de OAuth?**
  Respuesta: Porque es un cliente público: el secreto viajaría dentro del paquete, y cualquiera que descargue la app lo puede leer. Por eso usa PKCE, que reemplaza el secreto fijo por un verificador de un solo uso que se genera en cada inicio de sesión.
- **Una app intrusa recibe el código de autorización de Renata. ¿Por qué no puede canjearlo?**
  Respuesta: Porque el servidor exige el `code_verifier` cuyo SHA-256 es el reto que recibió en `/authorize`, y ese verificador nunca salió de la app legítima: por la URL solo viajó el reto.
- **¿Qué diferencia hay entre guardar el token en `SharedPreferences` y guardarlo cifrado con una clave del Android Keystore?**
  Respuesta: Las preferencias son texto en un archivo de la app, que se lee con un respaldo o con root. Con el Keystore, el token queda cifrado con una clave que no sale del hardware; sin ella, el archivo no sirve.
- **¿Por qué la documentación de Android pide incluir siempre un pin de respaldo?**
  Respuesta: Porque si el servidor cambia de clave o de autoridad y la app no tiene ese pin, rechaza todas las conexiones, y la única salida es publicar una versión nueva, que tarda en llegar a todos.
- **Esteban minifica y ofusca el código de la 2.3.1. ¿Queda protegida la clave de la pasarela?**
  Respuesta: No. La cadena sigue en el paquete porque el programa la necesita para mandarla; el buscador la encuentra igual. La ofuscación demora la lectura del código, no esconde los datos. La clave tiene que salir del paquete y rotarse.
- **¿Qué tiene la atestación que no tiene la detección de root hecha por la app?**
  Respuesta: Que decide el servidor, con una firma que produce el sistema con ayuda del hardware; la detección dentro de la app la desactiva quien controla el teléfono.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el Secure Enclave del iPhone y en qué se diferencia del chip StrongBox de Android?
   Pista: busca «Apple Platform Security Secure Enclave» y «Android StrongBox Keymaster».
2. ¿Cómo funcionan los enlaces universales de iOS y los App Links de Android, y por qué son una dirección de regreso más segura que un esquema propio?
   Pista: busca «apple-app-site-association» y «Digital Asset Links assetlinks.json».
3. ¿Qué son las llaves de acceso (*passkeys*) y cómo cambian el inicio de sesión en las apps?
   Pista: busca «WebAuthn passkeys FIDO Alliance».
4. ¿Cómo funcionan los registros de transparencia de certificados y quién los vigila?
   Pista: busca «Certificate Transparency [RFC 6962](https://www.rfc-editor.org/rfc/rfc6962)» y «crt.sh».

## Para saber más

### Para saber más

- [OWASP MASVS](https://mas.owasp.org/MASVS/) · el estándar con sus ocho grupos y 24 controles, en inglés
- [OWASP MASTG](https://mas.owasp.org/MASTG/) · la guía de pruebas para Android e iOS, en inglés
- [RFC 7636: Proof Key for Code Exchange](https://datatracker.ietf.org/doc/html/rfc7636) · PKCE, con el vector de prueba del apéndice B, en inglés
- [RFC 8252: OAuth 2.0 for Native Apps](https://datatracker.ietf.org/doc/html/rfc8252) · por qué una app inicia sesión en el navegador del sistema, en inglés
- [Network security configuration](https://developer.android.com/privacy-and-security/security-config) · la configuración de red de Android, con el pinning y sus advertencias, en inglés
- [NSPinnedDomains](https://developer.apple.com/documentation/bundleresources/information-property-list/nsapptransportsecurity/nspinneddomains) · el pinning declarado en el Info.plist de iOS, en inglés

---

# Pruebas y publicación

*La versión 2.4.0 de la app de Tienda Ejemplo ya no lleva secretos dentro y deja entrar a Renata con su huella. Falta lo más largo: probar que funciona, firmarla para que el teléfono confíe en ella, pasar la revisión de App Store y de Google Play, dársela primero a unos pocos y llegar a todos sin romper nada. Este capítulo recorre las pruebas de la lógica, de los componentes y de la interfaz con XCUITest, Espresso y Maestro, la firma con certificados, perfiles y claves, la ficha y los motivos de rechazo, TestFlight y las pistas de prueba, y la publicación por etapas que se detiene cuando suben los fallos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aplicaciones-moviles/10-pruebas-y-publicacion.html.

## Qué probar en una app (la pirámide de pruebas está en Ingeniería de software)

Esteban Arango tiene lista la versión 2.4.0 de la app de Tienda Ejemplo, con compilación 240: el inicio de sesión con PKCE y biometría del [capítulo 9](https://aaramirez.github.io/aplicaciones-moviles/09-seguridad-movil.html), el pago que ahora pasa por el servidor y unos arreglos en «Mis pedidos». En la web, si algo sale mal, Olga Montoya corrige el panel y en minutos todos tienen la versión nueva. En el teléfono no: cada versión pasa por la revisión de una tienda, tarda días en llegar a todos y hay personas que no actualizan nunca. Un error publicado se queda en el bolsillo de alguien. Por eso en móvil se prueba más antes de soltar, y se suelta de a poco.

> **Imagínalo así.** Publicar una app se parece a imprimir un libro, no a escribir en una pizarra. En la pizarra borras y corriges cuando quieras; un libro impreso ya está en las casas de los lectores, y una fe de erratas llega tarde y no a todos. Por eso una editorial corrige pruebas antes de imprimir y, si puede, saca primero una tirada corta.

Qué es una prueba automática, la **pirámide de pruebas** (*test pyramid*) con sus unitarias, de integración y de punta a punta, los dobles de prueba y TDD están explicados en [Ingeniería de software, cap. 8 «Pruebas»](https://aaramirez.github.io/desarrollo-de-aplicaciones/08-pruebas.html); cómo se prueban las pantallas de una aplicación web, en [Frontend, cap. 11](https://aaramirez.github.io/frontend/11-pruebas.html). En una app, la pirámide tiene tres pisos con nombre propio:

1. **Lógica sin interfaz.** El carrito, el cálculo del total, la decisión de actualizar, el `ViewModel` del capítulo 8. Corre en la computadora en milisegundos, sin teléfono.
2. **Componentes.** Una pantalla o un widget montado solo, con datos falsos: Compose, Flutter. Corre en segundos y sigue sin necesitar un teléfono completo.
3. **Interfaz de punta a punta.** La app instalada en un emulador, un simulador o un teléfono, manejada desde afuera como lo haría Renata: XCUITest, Espresso, Maestro. Tarda minutos y es la más frágil.

Lo que cambia respecto de la web es todo lo que el teléfono le hace a la app y que una persona notaría: la red que se cae a mitad del pago, el sistema que manda la app al fondo y la cierra, el permiso de notificaciones negado, la letra agrandada al 200 %, la pantalla girada, un teléfono de gama baja con poca memoria. Y la variedad de dispositivos: en Android, miles de modelos con pantallas y versiones distintas. Ninguna empresa los prueba todos; prueba la lógica a fondo, unas pocas pantallas en varios tamaños y deja que la publicación por etapas, al final del capítulo, encuentre el resto.

*Diagrama: **La pirámide de pruebas de la app.** Tres pisos, de abajo arriba, con un ejemplo de la app de Tienda Ejemplo en cada uno. Abajo, el más ancho: la lógica con `node:test`, XCTest o JUnit, «22,90 + 67,90 = 90,80 USD» y «la 2.3.1 debe actualizar», en milisegundos y sin teléfono. En el medio: componentes con Compose y las pruebas de widgets de Flutter, «agregar la cafetera muestra el total», en segundos y sin la app completa. Arriba, el más angosto: la interfaz con XCUITest, Espresso y Maestro en un emulador o un teléfono, «armar el carrito del pedido 60234», en minutos. A la izquierda, una flecha hacia arriba: más parecido a Renata. A la derecha, otra: más lento, más caro y más frágil. Por encima de la pirámide, en naranja, lo que ninguna prueba alcanza: miles de modelos de teléfono, que cubre la publicación por etapas.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/10-pruebas-y-publicacion.html#10-diagrama-1))

La lógica del carrito de la app vive en `cap10_pruebas_y_publicacion/carrito.mjs`, sin interfaz, y sus pruebas usan `node:test`. Una de ellas cuenta una historia: la primera versión del carrito sumaba precios con coma flotante, y el pedido 59521 daba `173.70000000000002` en lugar de 173,70. El arreglo fue contar en centavos enteros, y la prueba quedó para que nadie lo deshaga.

```
test("el pedido 59521: 1 reloj + 2 parlantes = 173,70 USD, exacto", () => {
  const c = agregar(agregar(crearCarrito(), reloj), parlante, 2);
  assert.equal(formatearDinero(totalCentavos(c)), "173,70 USD");
});
```

### Práctica (en la terminal): Las pruebas de la app y la que falla a propósito

Vas a correr las 23 pruebas del capítulo (carrito, ficha, publicación por etapas y versión mínima) y después la prueba roja, la del carrito con coma flotante. Necesitas el proyecto `tienda-movil` del capítulo 9 y Node 22.18 o más nuevo; si no lo tienes, descárgalo con las tres primeras líneas.

```
# Windows (PowerShell)
curl.exe -L -o tienda-movil.zip https://aaramirez.github.io/aplicaciones-moviles/tienda-movil.zip
tar -xf tienda-movil.zip
cd tienda-movil
node --test "cap10_pruebas_y_publicacion/*.test.mjs"
node --test cap10_pruebas_y_publicacion/carrito.rojo.mjs

# macOS y Linux
curl -L -o tienda-movil.zip https://aaramirez.github.io/aplicaciones-moviles/tienda-movil.zip
unzip tienda-movil.zip
cd tienda-movil
node --test "cap10_pruebas_y_publicacion/*.test.mjs"
node --test cap10_pruebas_y_publicacion/carrito.rojo.mjs
```

1. En la primera corrida, mira los nombres de las pruebas y el tiempo de cada una.
2. En la segunda, lee el mensaje de error y abre `carrito.rojo.mjs` para ver qué suma.

**Qué observar:** la primera termina con `tests 23`, `pass 23` y `fail 0`, y cada prueba tarda alrededor de un milisegundo en la máquina donde se escribió el curso: ninguna necesita teléfono, emulador ni red. La segunda termina con `fail 1` y muestra `actual: 173.70000000000002` contra `expected: 173.7`. `npm test` desde la raíz corre las del capítulo junto con las de los demás, y no toma la roja porque su nombre no termina en `.test.mjs`.

## Pruebas de widgets y de componentes

Una **prueba de componente** (*component test*) monta una sola pantalla, o una pieza de pantalla, con datos de prueba, sin abrir la app entera ni tocar la red. En los marcos declarativos del [capítulo 2](https://aaramirez.github.io/aplicaciones-moviles/02-ios.html) y del [capítulo 3](https://aaramirez.github.io/aplicaciones-moviles/03-android.html) es natural: si la interfaz es una función del estado, se le da un estado y se mira lo que dibuja.

Flutter lo llama **prueba de widget** (*widget test*). Corre con `flutter test`, sin emulador, en un entorno que dibuja los widgets en memoria. `WidgetTester` toca, escribe y desliza, y `find` busca por texto, por ícono o por clave. Lo importante es `pump()`: después de tocar un botón, el estado cambia pero la pantalla no se vuelve a dibujar hasta que la prueba lo pide.

```
testWidgets('agregar la cafetera y la olla muestra 90,80 USD', (WidgetTester tester) async {
  await tester.pumpWidget(const MaterialApp(home: PantallaCatalogo()));
  await tester.tap(find.text('Cafetera modelo A'));
  await tester.tap(find.text('Agregar al carrito'));
  await tester.pump();
  // ... la Olla modelo E ...
  expect(find.text('90,80 USD'), findsOneWidget);
});
```

Jetpack Compose tiene su equivalente en la biblioteca de pruebas de Compose: una **regla** (*rule*) de JUnit, `createComposeRule()`, monta el composable, y los **buscadores** (*finders*) como `onNodeWithText` lo recorren por el árbol de semántica, el mismo que usa el lector de pantalla. Estas pruebas corren como pruebas instrumentadas en un emulador o, con Robolectric, en la computadora.

```
reglaCompose.setContent { PantallaCatalogo(vm) }
reglaCompose.onNodeWithText("Cafetera modelo A").performClick()
reglaCompose.onNodeWithText("Agregar al carrito").performClick()
reglaCompose.onNodeWithText("90,80 USD").assertIsDisplayed()
```

En SwiftUI, Apple no trae una herramienta para montar y tocar una vista suelta. Lo habitual es probar el modelo de vista con **XCTest** o con **Swift Testing** (el marco de pruebas que Apple presentó en 2024, con `@Test` y `#expect`), y la vista con XCUITest, en la sección siguiente. Hay bibliotecas de la comunidad que lo hacen, y otras que comparan capturas de cada vista; son ejemplos del mercado, no parte de Xcode.

Los tres casos siguen la regla que se vio en Frontend: buscar como busca la persona, por el texto que ve o por su etiqueta de accesibilidad, y no por cómo está hecho por dentro. Una prueba que busca «Agregar al carrito» sobrevive a que Esteban cambie el botón de lugar; una que busca «el tercer hijo de la segunda columna», no.

## Pruebas de interfaz: XCUITest, Espresso y Maestro

Una **prueba de interfaz** (*UI test*) instala la app de verdad en un simulador, un emulador o un teléfono, y la maneja desde afuera: toca, escribe, desliza y comprueba lo que aparece. Es la que más se parece a Renata usando la app, y la más lenta.

**XCUITest** es la de Apple, incluida en Xcode. La prueba corre en un proceso aparte y ve la app a través de la accesibilidad, como VoiceOver: `app.buttons["Agregar al carrito"]` es el botón con ese nombre accesible. Por eso una app accesible es más fácil de probar, y una prueba que no encuentra un botón suele delatar un botón que VoiceOver tampoco encuentra.

```
let app = XCUIApplication()
app.launch()
app.staticTexts["Cafetera modelo A"].tap()
app.buttons["Agregar al carrito"].tap()
// ... la Olla modelo E ...
app.tabBars.buttons["Carrito"].tap()
XCTAssertTrue(app.staticTexts["90,80 USD"].waitForExistence(timeout: 5))
```

**Espresso** es la de Android, para las pantallas hechas con vistas. A diferencia de XCUITest, corre dentro del proceso de la app, y eso le permite **sincronizarse** sola: antes de cada acción espera a que el hilo principal esté libre, así que no hacen falta esperas fijas. Se escribe como una frase: `onView(withText("Escríbenos")).perform(click())`. Para las pantallas de Compose se usa la regla de Compose de la sección anterior, y las dos conviven en la misma prueba.

**Maestro** es una herramienta abierta que maneja apps de Android y de iOS (también de Flutter y React Native) desde afuera, con **flujos** (*flows*) escritos en YAML. No hace falta saber Swift ni Kotlin para leerlos, y por eso muchos equipos los usan para la prueba de punta a punta de los caminos principales. Este es el flujo `carrito.yaml` del proyecto, para leer:

```
appId: com.ejemplo.tienda
---
- launchApp:
    clearState: true
- assertVisible: "Catálogo"
- tapOn: "Cafetera modelo A"
- tapOn: "Agregar al carrito"
- back
- tapOn: "Olla modelo E"
- tapOn: "Agregar al carrito"
- tapOn: "Carrito"
- assertVisible: "90,80 USD"
- takeScreenshot: carrito-60234
```

La cabecera dice a qué app aplica (`appId`, el identificador `com.ejemplo.tienda`) y, después de `---`, cada línea es un paso: abrir la app con los datos borrados, tocar por el texto visible, volver con `back`, comprobar con `assertVisible` y guardar una captura. Maestro espera solo a que aparezca lo que busca, como Playwright en la web. El otro flujo del proyecto, `enlace-profundo.yaml`, abre `tiendaejemplo://pedidos/59521` con `openLink` y comprueba que aparece el pedido de Renata, el enlace profundo del [capítulo 6](https://aaramirez.github.io/aplicaciones-moviles/06-ciclo-de-vida.html). Se corren con `maestro test` y la carpeta de los flujos, con la app instalada en un emulador o un teléfono; si tienes Android Studio y su emulador, puedes probarlo, pero no es un requisito de este curso.

*Diagrama: **Tres herramientas para manejar la app desde afuera.** Tres columnas. XCUITest: de Apple, en Xcode, solo iOS, se escribe en Swift, corre en otro proceso y encuentra los elementos por accesibilidad. Espresso: de Google, solo Android, en Kotlin o Java, corre dentro del proceso de la app y se sincroniza con el hilo principal; para Compose, la regla de Compose. Maestro: abierta, Android e iOS (y Flutter y React Native), flujos en YAML, corre afuera con su CLI y espera sola. Abajo, en las tres, el mismo paso dibujado: tocar «Agregar al carrito» y comprobar «90,80 USD».* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/10-pruebas-y-publicacion.html#10-diagrama-2))

Las pruebas de interfaz corren en la integración continua sobre emuladores y simuladores, y para cubrir modelos reales existen **granjas de dispositivos** (*device farms*), servicios con cientos de teléfonos físicos en la nube; Firebase Test Lab y AWS Device Farm son ejemplos del mercado. Cómo se arma ese pipeline es tema de [DevOps](https://aaramirez.github.io/devops/temario.html).

## Firmar la app: certificados, perfiles y claves

Un teléfono no instala cualquier paquete. Exige que venga **firmado**: que lleve una firma digital hecha con una clave privada que solo tiene el desarrollador. La firma dice dos cosas: quién hizo el paquete y que nadie lo cambió después. Y algo más importante para el futuro: una actualización solo se instala encima de la app si viene firmada por la misma identidad. Si Esteban pierde esa identidad, la próxima versión no podría reemplazar a la anterior en los teléfonos.

> **Imagínalo así.** La firma de una app funciona como el sello lacrado de una carta antigua. El sello dice de quién viene y, si llega roto, alguien la abrió en el camino. Y si la siguiente carta llega con otro sello, el destinatario no la acepta como del mismo remitente.

**En Apple**, la cadena tiene cuatro piezas, todas en la cuenta del Apple Developer Program (99 USD por año de membresía, según la página de Apple):

- el **identificador de la app** (*App ID*), aquí `com.ejemplo.tienda`, con las capacidades que usa (notificaciones, Sign in with Apple, dominios asociados);
- un **certificado** (*certificate*): «Apple Development» para probar en teléfonos propios y «Apple Distribution» para publicar; Apple firma la clave pública de Esteban y la clave privada queda en su Mac;
- un **perfil de aprovisionamiento** (*provisioning profile*), que ata el App ID, el certificado y, en desarrollo, la lista de teléfonos donde se puede instalar;
- **App Store Connect**, el sitio donde se crea la ficha y adonde se sube la compilación.

Xcode puede manejar todo esto solo, con «Automatically manage signing». Al publicar, Xcode archiva la app (*Archive*), la firma con el certificado de distribución y la sube a App Store Connect; Apple vuelve a firmarla para distribuirla.

**En Google Play**, desde agosto de 2021 las apps nuevas se publican como **Android App Bundle** (AAB), un formato del que Google genera los APK optimizados para cada teléfono. Para eso, Google tiene que firmar esos APK, y lo hace con **Play App Signing** (firma de apps de Play):

- la **clave de firma de la app** (*app signing key*) la guarda Google, en su infraestructura de claves, y con ella firma lo que llega a los teléfonos;
- la **clave de subida** (*upload key*) la guarda Esteban, en un almacén de claves (un archivo `.jks`), y con ella firma el bundle antes de subirlo. Google comprueba esa firma para saber que el envío es suyo.

La separación tiene una ventaja enorme: si Esteban pierde la clave de subida o se la roban, no pierde la app. La Ayuda de Play Console describe cómo pedir que la cambien, con un certificado nuevo. Las apps nuevas quedan inscritas en Play App Signing de forma automática. La clave de subida, igual, se cuida como un secreto del capítulo 9: nunca en el repositorio, sí en el gestor de secretos del pipeline.

*Diagrama: **La firma y el viaje a la tienda, en Apple y en Google.** Dos franjas. Arriba, Apple: el código en Xcode → «Archive» → se firma con el certificado Apple Distribution y el perfil de aprovisionamiento → se sube a App Store Connect como la compilación 240 → TestFlight o revisión de la App Store → Apple la firma para distribuir → los iPhone. Abajo, Google: el código en Android Studio o Gradle → `bundleRelease` genera el AAB → se firma con la clave de subida (en el almacén de Esteban) → Play Console comprueba la clave de subida → Google genera los APK y los firma con la clave de firma de la app (en Google, con un candado) → pistas de prueba o producción → los teléfonos Android. Entre las dos franjas, la nota: «una actualización solo se instala si viene con la misma identidad de firma».* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/10-pruebas-y-publicacion.html#10-diagrama-3))

## App Store y Google Play: fichas, revisión y motivos comunes de rechazo

Antes de llegar a nadie, la app necesita una **ficha** (*store listing*): nombre, descripción, capturas, ícono, categoría, la URL de la política de privacidad y la información sobre los datos que recoge. En App Store Connect, el nombre va de 2 a 30 caracteres, el subtítulo hasta 30 y la descripción hasta 4.000; en Play Console, el nombre hasta 30, la descripción breve hasta 80 y la completa hasta 4.000, con entre 2 y 8 capturas de teléfono. Cada tienda pide además su declaración de privacidad: los **detalles de privacidad de la app** (*App Privacy*) en Apple y la sección de **Seguridad de los datos** (*Data safety*) en Google Play, que la Ayuda de Play Console exige completar incluso a las apps que no recogen ningún dato.

La carpeta del capítulo trae la ficha de la 2.4.0 en `ficha-tienda.json` y una lista que la revisa, `revisar-ficha.mjs`, con la fuente de cada regla.

Después viene la **revisión** (*review*). En Apple, una persona del equipo de App Review prueba la app contra las **App Store Review Guidelines**; en Google, la revisión combina sistemas automáticos y personas contra las políticas del programa para desarrolladores. Ninguna de las dos tiendas publica una lista oficial de «los rechazos más comunes» con cifras, así que no conviene repetir porcentajes que circulan sin fuente. Lo que sí está escrito son las reglas que más se tropiezan, y varias son de las primeras líneas de las guías:

| Regla | Qué dice | Cómo se tropieza la app de la tienda |
|---|---|---|
| Apple 2.1, completitud | La versión enviada debe ser final, sin textos de relleno ni enlaces rotos; si hay inicio de sesión, con una cuenta de demostración y el servidor encendido | Esteban olvida la cuenta de Renata para el revisor, o apaga el entorno de pruebas el fin de semana |
| Apple 2.3, metadatos exactos | La descripción, las capturas y la información de privacidad deben reflejar la app real | Capturas de una pantalla que ya no existe |
| Apple 4.2, funcionalidad mínima | La app debe ofrecer más que un sitio web empaquetado | Una híbrida que solo abre la web de la tienda, el riesgo del [capítulo 5](https://aaramirez.github.io/aplicaciones-moviles/05-hibridas-y-pwa.html) |
| Apple 5.1.1(v) y Google Play | Si la app permite crear cuentas, debe permitir eliminarlas desde la app; Google pide además un enlace web | Falta el botón «Eliminar mi cuenta» |
| Google Play, seguridad de los datos | La declaración debe estar completa y ser exacta | La app manda analítica que la declaración no menciona |
| Google Play, nivel de API | Desde el 31 de agosto de 2026, las apps nuevas y las actualizaciones deben apuntar a Android 16 (API 36) o más nuevo | La compilación sigue apuntando a una versión anterior |

Un rechazo no es el final: llega con la regla que se incumplió y una explicación, se corrige y se vuelve a enviar con una compilación nueva (la 241, si cambió el binario), o se responde en el centro de resoluciones de App Store Connect si fue un malentendido. La guía de Apple tiene también una lista de «antes de enviar» que conviene recorrer cada vez: probar contra fallos y errores, completar los metadatos, dar acceso completo al revisor y dejar encendidos los servicios del servidor durante la revisión.

> **Laboratorio interactivo: El recorrido de una app hasta la tienda: arma la ficha, firma, súbela y responde a un rechazo**
>
> Marca lo que tiene la ficha de la versión 2.4.0 (capturas, política de privacidad, cuenta de demostración, eliminación de cuenta, seguridad de los datos), elige con qué clave firmas y envíala a la revisión simulada de App Store o de Google Play. Si la rechazan, lee la regla que citan, corrige y vuelve a enviar con la compilación siguiente. La revisión es simulada con reglas fijas tomadas de las guías públicas; los tiempos de espera no son reales.
>
> Revisión simulada con reglas fijas tomadas de las App Store Review Guidelines y de la Ayuda de Play Console. Los mensajes no son textos reales de Apple ni de Google, y no hay tiempos de espera.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-moviles/10-pruebas-y-publicacion.html#10-lab-1

### Práctica (en la terminal): La lista de la ficha y una publicación por etapas simulada

Vas a revisar la ficha de la 2.4.0, a romperla a propósito y a correr el escenario de la publicación por etapas que usa el laboratorio del final del capítulo. Desde la carpeta `tienda-movil`:

```
node cap10_pruebas_y_publicacion/revisar-ficha.mjs
node cap10_pruebas_y_publicacion/lanzamiento.mjs
```

1. Abre `cap10_pruebas_y_publicacion/ficha-tienda.json`, borra el bloque `"cuentaDemo"` (con su coma) y vuelve a correr la primera línea. Después restáuralo.
2. En la salida de la segunda línea, busca en qué etapa se detiene la 2.4.0 en cada tienda.

**Qué observar:** la primera línea imprime 17 casillas marcadas y «Lista completa: 17 de 17.»; sin la cuenta de demostración, la casilla de «App Store, 2.1 y Before You Submit» queda vacía, la lista termina en «Faltan 1» y el código de salida es 1. La segunda muestra que en Google Play la 2.4.0 pasa el 1 % (400 usuarios, 3 con fallo, 0,75 %) y se detiene en el 5 % (2000 usuarios, 26 con fallo, 1,30 %), y que en App Store se pausa en la fase del día 2 (800 usuarios, 10 con fallo, 1,25 %). La 2.4.1 llega al 100 % en las dos. Los usuarios y los fallos son simulados; el umbral de 1,09 % es el de Android vitals.

## Pruebas con usuarios: TestFlight y pistas de prueba

Las pruebas automáticas dicen si la app hace lo que Esteban pensó. Las personas dicen si eso era lo que hacía falta, y encuentran lo que nadie pensó: el teléfono viejo de un tío, la red del metro, el texto que no se entiende. Por eso, antes de la tienda, la app pasa por **pruebas beta** (*beta testing*) con usuarios reales.

En Apple, la herramienta es **TestFlight**. Según la documentación de Apple, admite hasta 100 **testers internos** (miembros del equipo en App Store Connect) y hasta 10.000 **testers externos**, invitados por correo o por un enlace público. Cada compilación se puede probar durante 90 días. La primera compilación que se comparte con testers externos pasa por la revisión beta de Apple; los internos la reciben sin esperar.

En Google Play, la misma idea se organiza en **pistas** (*tracks*):

- **prueba interna** (*internal testing*): hasta 100 testers, para las primeras revisiones del equipo; la Ayuda de Play Console advierte que puede no pasar por las revisiones habituales;
- **prueba cerrada** (*closed testing*): un grupo invitado, en listas de hasta 2.000 testers;
- **prueba abierta** (*open testing*): cualquiera puede unirse desde la ficha de Play;
- **producción** (*production*): todos.

Para las **cuentas personales** de desarrollador creadas después del 13 de noviembre de 2023, Google agregó un requisito: antes de pedir acceso a producción, hay que correr una prueba cerrada con al menos 12 testers que hayan estado inscritos sin interrupción durante al menos 14 días. Tienda Ejemplo publica con una cuenta de organización, así que no le aplica, pero es lo primero que encuentra quien publica su primera app por su cuenta.

*Diagrama: **Las pistas de prueba de las dos tiendas, de menos a más gente.** Dos escaleras paralelas. Apple: testers internos de TestFlight (hasta 100, sin revisión) → testers externos (hasta 10.000, la primera compilación pasa la revisión beta) → revisión de la App Store → publicación (con o sin fases). Google: prueba interna (hasta 100) → prueba cerrada (listas de hasta 2.000; para cuentas personales nuevas, 12 testers durante 14 días antes de producción) → prueba abierta → producción (con etapas). Al costado, una barra que crece: cuánta gente ve cada compilación. Abajo, la duración de una compilación en TestFlight: 90 días.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/10-pruebas-y-publicacion.html#10-diagrama-4))

## Publicación por etapas, actualizaciones forzadas y reportes de fallos (el pipeline está en DevOps)

La versión 2.4.0 pasó la revisión. Esteban podría darle a todos de una vez, pero sabe que las pruebas no cubren miles de modelos de teléfono. La **publicación por etapas** (*staged rollout*) da la versión primero a una parte pequeña de los usuarios, mide y sube el porcentaje solo si todo va bien.

Las dos tiendas lo hacen distinto:

- **App Store: publicación por fases** (*phased release*). Dura 7 días con porcentajes fijos: 1 %, 2 %, 5 %, 10 %, 20 %, 50 % y 100 %. Llega a una muestra al azar de usuarios con las **actualizaciones automáticas** activadas; quien entra a la App Store y actualiza a mano la recibe igual. Se puede pausar hasta 30 días en total y retomar donde quedó, o soltar a todos de una vez.
- **Google Play: lanzamiento por etapas** (*staged rollout*). Quien publica elige el porcentaje, y Google advierte que no sube solo. Se puede **detener**: nadie más la recibe, y quienes ya la tienen se quedan con ella. Al reanudar, sigue con el mismo grupo de usuarios. Solo sirve para actualizaciones, no para la primera publicación de una app.

*Diagrama: **La publicación por etapas en las dos tiendas.** Una gráfica de porcentaje de usuarios contra tiempo. En azul, la escalera fija de Apple: 1, 2, 5, 10, 20, 50 y 100 % en siete días, con una pausa dibujada en el día 2. En verde, la escalera de Esteban en Google Play: 1 %, 5 %, 20 %, 50 % y 100 %, cada escalón cuando él decide. Debajo, la tasa de fallos de la 2.4.0 en cada escalón (0,75 %, 1,30 %) contra la línea punteada naranja del umbral de 1,09 % de Android vitals, y una señal de «alto» que detiene la escalera en el 5 %. A la derecha, la nota: quienes ya recibieron la 2.4.0 se quedan con ella hasta la 2.4.1.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/10-pruebas-y-publicacion.html#10-diagrama-5))

¿Cuándo detener? Hace falta un número. Google publica uno en **Android vitals**: una tasa de **fallos percibidos por el usuario** (*user-perceived crash rate*) de 1,09 % o más, en promedio de todos los dispositivos, o de 8 % en un modelo de teléfono, es «mal comportamiento» y puede bajar la visibilidad de la app en Play. Google la mide por usuario activo por día, sobre los últimos 28 días. La regla de Esteban, en `lanzamiento.mjs`, usa ese umbral y otra condición: con menos de 300 usuarios, el número todavía es ruido, salvo que ya duplique el umbral.

```
export function decidirEtapa({ usuarios, conFallo, umbral = 0.0109, minUsuarios = 300 }) {
  const tasa = usuarios ? conFallo / usuarios : 0;
  if (tasa >= 2 * umbral && conFallo >= 3) return { decision: "detener", tasa };
  if (usuarios < minUsuarios) return { decision: "esperar", tasa };
  if (tasa >= umbral) return { decision: "detener", tasa };
  return { decision: "seguir", tasa };
}
```

En el escenario simulado, la app tiene 40.000 usuarios activos por día en Android y la 2.4.0 trae un error en la pantalla de pago nueva. En el 1 % (400 personas) solo 3 tienen un fallo: 0,75 %, por debajo del umbral, y la suerte esconde el problema. En el 5 % (2.000 personas), 26: 1,30 %, y la regla dice detener. Si Esteban hubiera soltado a todos, serían unas 520 personas por día con la app cerrándose al pagar. Detiene, corrige y publica la 2.4.1 (compilación 241), que vuelve a la tasa de siempre, alrededor de 0,4 %, y llega al 100 %.

> **Laboratorio interactivo: Publicación por etapas: sube el porcentaje de usuarios y detén el lanzamiento cuando suben los fallos**
>
> Elige la tienda (Google Play o App Store) y la versión (2.4.0 o 2.4.1), y sube el porcentaje de usuarios etapa por etapa. En cada una mira cuántos usuarios tienen la versión, cuántos tuvieron un fallo, la tasa contra el umbral de 1,09 % y lo que recomienda la regla del capítulo. Decide tú: detén el lanzamiento o ignora la alarma y mira cuántas personas más se encuentran con el error. Los usuarios y los fallos son simulados, con las mismas cifras de `lanzamiento.mjs`.
>
> Simulado: 40.000 usuarios activos por día y fallos fijos por etapa, los mismos de `cap10_pruebas_y_publicacion/lanzamiento.mjs`. El umbral de 1,09 % es el de Android vitals; Google lo mide por usuario activo diario en 28 días, aquí se mide por etapa.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-moviles/10-pruebas-y-publicacion.html#10-lab-2

### Los reportes de fallos

Para tener esa tasa hace falta saber cuándo se cierra la app. Las dos plataformas recogen los fallos de los usuarios que aceptan compartir datos de diagnóstico: Android vitals en Play Console y el organizador de Xcode con los reportes de App Store Connect. Muchos equipos suman una herramienta de **reportes de fallos** (*crash reporting*) dentro de la app, como Firebase Crashlytics o Sentry (ejemplos del mercado), que agrupa cada fallo con su pila de llamadas y el modelo de teléfono. Las cifras no coinciden entre sí, y la misma página de Android vitals explica por qué: vitals cuenta por usuario activo por día y Crashlytics, por sesión. Si una persona abrió la app tres veces en un día y falló una, vitals anota 100 % y Crashlytics 33 %. Lo que importa es usar siempre la misma medida para decidir.

Para que esos reportes se lean, la pila de llamadas tiene que traducirse a nombres de funciones: el código de publicación va ofuscado con R8 o compilado sin símbolos, así que se suben los **archivos de símbolos** (los `dSYM` de Xcode y el archivo de mapeo de R8) junto con cada compilación.

### Las actualizaciones forzadas

Detener la 2.4.0 en el 5 % deja a 2.000 personas con ella. Y hay un problema mayor del capítulo 9: la clave de la Pasarela Ejemplo que traía la 2.3.1 se anuló, así que esas versiones ya no pueden pagar. Hace falta que actualicen.

Una **actualización forzada** (*forced update*) es una pantalla que bloquea la app hasta que se instala una versión mínima. Ni iOS ni la App Store traen una forma de hacerlo: la app le pregunta a su propio servidor cuál es la versión mínima y la recomendada, y decide. En Android, Google Play ofrece la API de **actualizaciones en la app** (*in-app updates*), con un modo **inmediato**, que ocupa toda la pantalla hasta que la actualización termina, y uno **flexible**, que la descarga en segundo plano mientras la persona sigue usando la app. La política se guarda en el servidor, para poder cambiarla sin publicar otra versión. La de Tienda Ejemplo, en `politica-version.json`, dice mínima 2.4.0 y recomendada 2.4.1:

```
export function decidirActualizacion(instalada, { minima, recomendada }) {
  if (compararVersiones(instalada, minima) < 0) return "obligatoria";
  if (compararVersiones(instalada, recomendada) < 0) return "sugerida";
  return "ninguna";
}
```

La 2.3.1 ve una pantalla que no se puede cerrar con un botón a la tienda; la 2.4.0 ve un aviso que se puede cerrar; la 2.4.1, nada. Las versiones se comparan como números: «2.10.0» es más nueva que «2.9.9», aunque como texto parezca lo contrario. Y una advertencia: una actualización obligatoria es una herramienta de emergencia, porque bloquea a personas que quizás tienen poca señal o poco espacio. Se usa para la seguridad y para cambios incompatibles de la API, no para promocionar una función nueva.

*Diagrama: **La decisión de actualizar al abrir la app.** Tres participantes con sus líneas de vida: la app en el teléfono, la API de Tienda Ejemplo y la tienda. ① Al abrir, la app pide la política de versiones. ② La API responde mínima 2.4.0 y recomendada 2.4.1. ③ La app compara su versión. Tres ramas: con la 2.3.1, «obligatoria»: pantalla que bloquea, con el botón «Actualizar» que abre la tienda (en Android, el modo inmediato de las actualizaciones en la app); con la 2.4.0, «sugerida»: un aviso que se puede cerrar (en Android, el modo flexible); con la 2.4.1, «ninguna»: sigue al catálogo. A la derecha, la nota: la política vive en el servidor y se cambia sin publicar.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/10-pruebas-y-publicacion.html#10-diagrama-6))

Todo esto, en un equipo, corre dentro de un pipeline: compilar, probar, firmar con las claves del gestor de secretos, subir a TestFlight y a la pista interna, y promover. Herramientas como fastlane o los servicios de integración continua para móvil lo automatizan (ejemplos del mercado). Cómo se diseña ese pipeline es tema de [DevOps](https://aaramirez.github.io/devops/temario.html).

> **En la práctica.** **El calendario de una versión en Tienda Ejemplo.** Esteban cierra la 2.4.0 un lunes y la integración continua corre las pruebas de lógica y de componentes en cada cambio, y los flujos de Maestro en emuladores cada noche. El martes la sube a TestFlight y a la prueba interna: la usa el equipo, incluidas Olga y la gente de atención. El miércoles pasa a testers externos y a la prueba cerrada, con un grupo de clientes que se ofreció. Con la revisión aprobada, el lanzamiento empieza en el 1 % en Play y con la publicación por fases en la App Store, y alguien mira Android vitals y los reportes de fallos cada mañana antes de subir el escalón. Nadie publica un viernes por la tarde: si algo sale mal, tiene que haber quien detenga el lanzamiento.

## Lo que te llevas

**Publicar por etapas y medir antes de llegar a todos.** En el teléfono, un error publicado se queda en el bolsillo de la gente, así que se prueba más antes de soltar. La pirámide de la app tiene la lógica en la base (el carrito en centavos, la versión mínima), los componentes en el medio (las pruebas de widgets de Flutter y la regla de Compose) y la interfaz arriba, con XCUITest, Espresso o los flujos en YAML de Maestro, que buscan lo que ve la persona. La firma dice quién hizo el paquete y es la llave de cada actualización: en Apple, certificado, perfil e identificador; en Google, la clave de subida de Esteban y la clave de firma que guarda Play App Signing. La ficha y la revisión siguen reglas escritas: la cuenta de demostración, metadatos exactos, eliminar la cuenta, la seguridad de los datos y el nivel de API. TestFlight y las pistas de Play ponen la app en manos de personas antes de la tienda. Y la publicación por etapas, con el umbral de 1,09 % de Android vitals, detiene la 2.4.0 en el 5 % antes de que el error llegue a todos, mientras la actualización forzada saca de circulación la versión con la clave anulada. En el capítulo siguiente, todo lo aprendido se vuelve instrucciones para que un asistente de IA genere una app que pase esta misma revisión.

## Pruébate

### Pruébate

- **¿Por qué la lógica del carrito se prueba sin teléfono, y qué se gana?**
  Respuesta: Porque no depende de la interfaz ni de la red: corre en milisegundos en la computadora, en cada cambio, y la pantalla solo muestra su resultado. Las pruebas en el teléfono son más lentas y frágiles, y se reservan para los caminos principales.
- **¿Qué diferencia práctica tiene Espresso con XCUITest?**
  Respuesta: Espresso corre dentro del proceso de la app y se sincroniza con el hilo principal, así que espera solo antes de cada acción. XCUITest corre en otro proceso y ve la app por accesibilidad, como VoiceOver.
- **Esteban pierde la clave de subida de Google Play. ¿Pierde la app?**
  Respuesta: No. Con Play App Signing, la clave que firma lo que llega a los teléfonos la guarda Google; la clave de subida se puede cambiar pidiéndolo en Play Console con un certificado nuevo.
- **¿Por qué la regla 2.1 de Apple suele rechazar apps con inicio de sesión?**
  Respuesta: Porque el revisor necesita entrar: la guía pide una cuenta de demostración activa (o un modo de demostración aprobado) y los servicios del servidor encendidos durante la revisión.
- **En el escenario del capítulo, ¿por qué el 1 % no detectó el error de la 2.4.0?**
  Respuesta: Porque con 400 usuarios, 3 fallos (0,75 %) o 5 es cuestión de suerte. Al 5 %, con 2.000 usuarios, la tasa de 1,30 % superó con claridad el umbral de 1,09 %. Por eso se sube de a poco y se mide en cada etapa.
- **¿Qué pasa con los usuarios que ya recibieron una versión cuando se detiene un lanzamiento por etapas en Google Play?**
  Respuesta: Se quedan con esa versión: detener solo impide que la reciban otros. Hace falta publicar una corrección, y si la versión es peligrosa, una actualización obligatoria.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un emulador y en qué se diferencia de un simulador, como el de iOS?
   Pista: busca «Android Emulator vs iOS Simulator» y qué ejecuta cada uno.
2. ¿Qué es Robolectric y cómo corre pruebas de Android sin emulador?
   Pista: busca «Robolectric» en la documentación de pruebas de Android.
3. ¿Qué es un archivo dSYM y cómo convierte una dirección de memoria en el nombre de una función?
   Pista: busca «symbolicate crash reports Xcode».
4. ¿Cómo funciona el versionado semántico y qué significa cada número de 2.4.1?
   Pista: busca «semver.org».
5. ¿Qué es una bandera de función (*feature flag*) y cómo se combina con una publicación por etapas?
   Pista: busca «feature flags progressive delivery».

## Para saber más

### Para saber más

- [App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/) · las reglas de la revisión de Apple, con la lista de antes de enviar, en inglés
- [Release a version update in phases](https://developer.apple.com/help/app-store-connect/update-your-app/release-a-version-update-in-phases) · la publicación por fases de 7 días, en inglés
- [Release app updates with staged rollouts](https://support.google.com/googleplay/android-developer/answer/6346149?hl=en) · el lanzamiento por etapas de Google Play, en inglés
- [Android vitals](https://developer.android.com/topic/performance/vitals) · los umbrales de fallos y ANR, y cómo se miden, en inglés
- [Use Play App Signing](https://support.google.com/googleplay/android-developer/answer/9842756?hl=en) · la clave de firma de la app y la de subida, en inglés
- [Maestro: Writing your first flow](https://docs.maestro.dev/getting-started/writing-your-first-flow) · los flujos en YAML de Maestro, en inglés

---

# Prompts para generar una app móvil de producción

*Pídele a un asistente de IA «la pantalla mis pedidos» y en un minuto tendrás una que se ve bien en el simulador, con buena señal y la letra normal. También tendrá una pantalla en blanco cuando la API falle o el teléfono pierda la red, nada que decir cuando no haya pedidos, texto que no crece con la letra del sistema y botones sin nombre para el lector de pantalla. Este capítulo convierte lo que el curso enseñó en instrucciones por escrito: el archivo de instrucciones de la app, un prompt para cada pieza (el esqueleto, la pantalla, los datos, la seguridad, la calidad y la tienda) y una lista de criterios que se revisa en el simulador antes de subir a la tienda, porque el asistente no los supone.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aplicaciones-moviles/11-prompts-movil-produccion.html.

## Lo que separa una demo de una app que se publica: estados de carga y error, sin conexión, accesibilidad, rendimiento, seguridad y tienda

Esteban Arango ya construyó la pantalla «Mis pedidos» de la app de Tienda Ejemplo en cada enfoque del curso. Ahora quiere saber cuánto de ese trabajo puede pedirle a un asistente de código. Empieza por lo más natural:

```
Haz la pantalla «mis pedidos» de la app de la tienda, que muestre los pedidos de /api/v1/pedidos.
```

Lo que devuelve un asistente con un pedido así suele parecerse al archivo `cap11_prompts_movil_produccion/ejemplos/demo/app.js` del proyecto. Ese archivo es un **ejemplo ilustrativo escrito a mano para el curso**, imitando la forma típica de esas respuestas, y lo dice en su encabezado: no es la salida de ningún asistente en particular, y la tuya será distinta. Con la API sana y buena señal funciona: aparecen el 59521 de Renata Ortiz, el 59540 y los demás. Leído con lo que enseñó el curso, falla en casi cada línea:

```
fetch("/api/v1/pedidos?clienteId=1042")        // sin repositorio ni copia local: sin red, nada
  .then((r) => r.json())                       // no mira si la respuesta fue un error
  .then((json) => {
    lista.innerHTML = json.data                // con un 503, data es undefined y esto rompe
      .map((p) => `<div class="fila" onclick="…">` +  // un div no es un botón para el lector
                  `#${p.pedidoId} … $${p.total.monto}`)  // 173.70 en lugar de $173,70
      .join("");                               // lista vacía: pantalla en blanco, sin decir nada
  });
```

Y su hoja de estilos fija todo en píxeles (`.fila { height: 48px; font-size: 14px }`), con un botón ⟳ sin nombre y un `maximum-scale=1` que impide ampliar con dos dedos.

> **Imagínalo así.** Es como pedirle a un carpintero «una silla» y mostrarle solo una foto de un comedor. Te entrega una silla preciosa, que se ve bien en la foto. Nadie le dijo que la van a usar todos los días, que la casa tiene un abuelo que necesita apoyabrazos, que a veces se va la luz y hay que encontrarla a oscuras, ni que antes de entrar a la casa la revisa un inspector con su lista. Hizo exactamente lo que le pidieron, para la única situación que le mostraron.

El asistente no se equivocó: hizo lo más probable con lo que recibió, y lo más probable es la pantalla de un tutorial, escrita para el **camino feliz** (*happy path*): la API responde, hay pedidos, hay señal y quien la usa ve bien la letra normal. La app de la tienda vive en el bolsillo de Renata, con la red que va y viene, la letra agrandada y, para otros clientes, con un lector de pantalla. Lo que separa una demo de una app que se publica es lo que nadie ve cuando todo sale bien, y este curso le dedicó un capítulo a cada cosa:

- los **estados** de carga, vacío y error, y el **sin conexión** (capítulos 5 y 7);
- la **accesibilidad**: la letra del sistema, los objetivos táctiles y los lectores de pantalla (*screen readers*), **VoiceOver** en iOS y **TalkBack** en Android, que leen en voz alta lo que hay en la pantalla (sus bases, para la web, están en [«Frontend», capítulo 9](https://aaramirez.github.io/frontend/09-accesibilidad.html));
- el **rendimiento** y la **batería**: no hacer en el teléfono lo que no hace falta (capítulos 4 y 6);
- la **seguridad**: dónde viven los tokens y qué no puede ir en el paquete (capítulo 9);
- la **tienda**: lo que la revisión pide para dejar entrar la app (capítulo 10).

Ninguna aparece si no se pide.

El método general para trabajar con asistentes y agentes de código está en [«Ingeniería de software», capítulo 11](https://aaramirez.github.io/desarrollo-de-aplicaciones/11-programar-con-ia.html), y este capítulo lo da por sabido. Lo que agrega son los prompts especializados de una app móvil. Los del servidor están en [«Backend y APIs», capítulo 25](https://aaramirez.github.io/backend/25-prompts-backend-produccion.html) y los de la web en [«Frontend», capítulo 13](https://aaramirez.github.io/frontend/13-prompts-frontend-produccion.html): este capítulo usa su misma forma.

*Diagrama: **La misma pantalla en seis situaciones, con el prompt corto y con los del capítulo.** Dos filas de seis teléfonos pequeños. Columnas: con datos, cargando, sin pedidos, API en 503, sin red y letra al 200 %. Arriba, la demo: la lista aparece con datos (verde); mientras carga, pantalla en blanco; sin pedidos, en blanco; con el 503, en blanco y un error en la consola; sin red, la página de error del navegador; con la letra grande, el texto no crece (cinco en naranja). Abajo, la versión de producción: la lista con «$173,70»; «Cargando tus pedidos…»; «Todavía no tienes pedidos.» con «Ir al catálogo»; «No pudimos cargar tus pedidos.» con el código para soporte y «Reintentar»; «Sin conexión. Datos guardados el …» con la última lista; las filas que crecen con la letra (las seis en verde).* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/11-prompts-movil-produccion.html#11-diagrama-1))

> **Laboratorio interactivo: La misma pantalla con un prompt corto y con uno completo, en el teléfono simulado: ponlo en modo avión, agranda la letra y activa el lector de pantalla**
>
> Elige cómo responde la API (normal, lenta, sin pedidos o caída con 503), pon el teléfono en modo avión, sube la letra del sistema y activa el lector de pantalla. Pulsa «Abrir mis pedidos» y mira qué hace cada versión mientras carga y cuando termina, y qué anunciaría el lector en cada fila. Los pedidos son los de Renata que devuelve la API del proyecto; la red y el sistema son simulados.
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-moviles/11-prompts-movil-produccion.html#11-lab-1

## El archivo de instrucciones de la app: arquitectura, flujo de datos, plataforma, convenciones y comandos (el método general está en Ingeniería de software)

Esteban no quiere repetir en cada prompt que la app lee de la base local o que el dinero no se suma en el teléfono. Lo que vale para todo el proyecto va una sola vez en el **archivo de instrucciones** (*instructions file*), que el agente lee al empezar cada sesión: `AGENTS.md`, `CLAUDE.md` o el que use tu herramienta. El proyecto trae uno de ejemplo, `cap11_prompts_movil_produccion/AGENTS.ejemplo.md`, con otro nombre para que ningún agente lo lea sin que lo copies. Tiene once partes; estas cinco son las que el temario de este capítulo nombra.

**La plataforma.** Es la única sección que cambia de un proyecto a otro, y por eso va aparte, con una lista cerrada: la PWA sin bibliotecas; Flutter con BLoC y una base local; React Native con su nueva arquitectura; o la nativa, con SwiftUI y SwiftData en iOS y Compose, `ViewModel` y Room en Android. Y una regla que el asistente rompe si no la lee: «No agregues dependencias: si crees que hace falta una, dilo y espera». Un asistente agrega paquetes con facilidad, y en el teléfono cada uno pesa en la descarga, en el arranque y en la revisión de seguridad.

**La arquitectura y el flujo de datos.** Módulos por funcionalidad (catálogo, carrito, pedidos, cuenta), flujo en una sola dirección y la frase que más cambia el código generado: «La base local es la fuente de verdad: la pantalla lee de ella y la red solo la llena». Es el *offline-first* del capítulo 7 y el repositorio del capítulo 8, dichos en una línea.

**El contrato de la API.** No se negocia, y viene de los lineamientos de referencia de [«Backend y APIs», capítulo 14](https://aaramirez.github.io/backend/14-lineamientos.html): el sobre `{"data": …}`, el error con `codigo` y `traceId`, qué se reintenta y qué no, la `Idempotency-Key` en cada envío y el dinero como texto que no se suma.

**Las convenciones.** Cinco estados en cada pantalla que pide datos; ningún texto escrito en el código de una pantalla; la letra del sistema hasta el 200 %; objetivos táctiles con números; tokens en Keychain o Keystore; ningún secreto en el paquete.

**Los comandos.** El agente los usa para comprobarse a sí mismo: las pruebas de la plataforma y `node cap11_prompts_movil_produccion/criterios.mjs`. Un comando que da verde o rojo vale más que diez líneas de consejos.

Las otras partes dicen qué es la app y quién la usa (con una mano, con mala señal, con la letra grande), las reglas de **seguridad** y de **tiendas**, las **reglas para el agente** (un plan antes de cada cambio no trivial, no borrar pruebas, no inventar campos de la API) y qué significa **terminado**.

*Diagrama: **Tres capas de instrucciones y una de comprobación.** De arriba abajo, cuatro franjas. Arriba, el archivo de instrucciones de la app (`AGENTS.md`), lo que vale siempre, con sus partes como etiquetas: qué es, plataforma, arquitectura, contrato de la API, pantallas, accesibilidad, seguridad, tiendas, comandos y terminado; la etiqueta «plataforma» resaltada, porque es la única que cambia de un proyecto a otro. En el medio, los prompts por pieza, uno al lado del otro: esqueleto, pantalla, datos, seguridad, calidad y tienda. Debajo, el pedido del día: «la pantalla Mis pedidos». Abajo, separada por una línea gruesa, la comprobación: las pruebas, el modo avión, la letra al 200 %, el lector de pantalla y la lista de criterios, con la nota «el asistente lee las tres de arriba y casi siempre las sigue; la de abajo es la que no se salta».* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/11-prompts-movil-produccion.html#11-diagrama-2))

El archivo es **contexto, no un candado**: el modelo lo lee y casi siempre lo sigue, y por eso lo que no puede fallar (los estados, el sin conexión, los tokens) tiene además una prueba o una revisión que lo vigila. Y es **corto y concreto**: «objetivos táctiles de al menos 44 × 44 pt en iOS y 48 × 48 dp en Android» rinde mucho más que «haz la app accesible».

## Prompt para el esqueleto: módulos por funcionalidad, navegación, inyección de dependencias y configuración por entorno

Con el archivo en su lugar, el primer prompt pide la estructura, sin pantallas terminadas. Todos los prompts del capítulo están en `cap11_prompts_movil_produccion/prompts/`, cada uno en su archivo de texto.

### Prompt para la IA: Prompt para el esqueleto de la app

```
Contexto: app de Tienda Ejemplo para sus clientes (identificador com.ejemplo.tienda). Lee AGENTS.md antes de empezar y síguelo; la plataforma está en su sección «Plataforma».

Objetivo: el esqueleto de la app, sin pantallas terminadas.
1. Módulos por funcionalidad: catalogo, carrito, pedidos y cuenta. Cada uno con su pantalla, su ViewModel (o el equivalente de la plataforma), su repositorio y sus pruebas. Un módulo no importa archivos internos de otro: lo común va en compartido/.
2. Navegación: pestañas Catálogo, Carrito, Mis pedidos y Cuenta. Enlaces profundos: https://www.tienda.ejemplo.com/pedidos/{pedidoId} (enlace universal o de app) y tiendaejemplo://pedidos/{pedidoId} abren el detalle de ese pedido, también con la app cerrada.
3. Inyección de dependencias: el cliente de la API, la base local y el almacén seguro se crean en un solo lugar y se pasan por constructor; nada de objetos globales que las pruebas no puedan reemplazar.
4. Configuración por entorno: desarrollo, pruebas y producción. En desarrollo la API es http://10.0.2.2:8000 en el emulador de Android y http://localhost:8000 en el simulador de iOS; HTTP sin cifrar solo en desarrollo. En producción, https://www.tienda.ejemplo.com. Ninguna URL ni clave escrita en el código de las pantallas.
5. Versiones: en Android, targetSdk 36 (lo exige Google Play desde el 31 de agosto de 2026).

Restricciones: no agregues dependencias que no estén en AGENTS.md; si crees que hace falta una, dilo y espera.
Terminado: la app compila y abre con las cuatro pestañas vacías; una prueba abre tiendaejemplo://pedidos/59521 y llega a la pantalla del detalle; los comandos de AGENTS.md pasan.
Antes de escribir código, dame un plan corto con el árbol de carpetas y espera mi visto bueno.
```

Cada punto evita un problema que aparece meses después. Los **módulos por funcionalidad** impiden el archivo `utils` que crece sin dueño. Los **enlaces profundos** (capítulo 6) se piden desde el esqueleto porque cambian la navegación entera: la notificación «Tu pedido 59521 salió» tiene que abrir ese pedido aunque la app esté cerrada, y eso no se agrega fácil al final. La **inyección de dependencias** (capítulo 8) es lo que permite que una prueba cambie la API real por una falsa.

La **configuración por entorno** trae dos detalles que un asistente no supone. El emulador de Android no ve la computadora en `localhost`: según la documentación de Android, `10.0.2.2` es el alias especial de la interfaz de bucle local de la máquina de desarrollo. Y desde Android 9 (API 28) el tráfico HTTP sin cifrar está desactivado por omisión, así que la excepción para `10.0.2.2` tiene que existir solo en la configuración de desarrollo. Si el prompt no lo dice, el asistente suele resolver el error de conexión activando HTTP sin cifrar para toda la app, también en producción.

El **`targetSdk` 36** es un dato con fecha: según la documentación de Android, desde el 31 de agosto de 2026 Google Play solo acepta apps nuevas y actualizaciones que apunten a Android 16 (API 36) o más nuevo, como contó el capítulo 3. Un asistente entrenado antes de esa fecha propondrá un número viejo si no se lo das.

La última línea, el plan antes del código, es la del método general: un árbol de carpetas se corrige en un minuto, y un esqueleto entero mal armado, en una tarde.

## Prompt para una pantalla completa: estados vacío, cargando, error y sin conexión, accesibilidad y textos traducibles

### Prompt para la IA: Prompt para la pantalla «Mis pedidos»

```
Contexto: sigue AGENTS.md. Módulo pedidos, ya creado por el esqueleto. La usuaria de prueba es renata.ortiz (clienta 1042).

Objetivo: la pantalla «Mis pedidos».
- Pide GET /api/v1/pedidos?clienteId=1042&limite=20 a través del repositorio de pedidos (nunca desde la pantalla).
- Cinco estados, cada uno con su texto (todos en el archivo de textos, nada escrito en la pantalla):
  cargando: «Cargando tus pedidos…», anunciado por el lector de pantalla;
  lista: una fila por pedido con el número, el estado, la fecha y el total, y el botón «Ver detalle» (nombre accesible «Ver detalle del pedido 59521»);
  vacío: «Todavía no tienes pedidos.» y el botón «Ir al catálogo»;
  error: «No pudimos cargar tus pedidos.», el código para soporte (el traceId) y «Reintentar»;
  sin conexión: la última copia guardada con «Sin conexión. Datos guardados el …»; si no hay copia, «Sin conexión. Cuando vuelva la señal verás tus pedidos aquí.»
- Al volver la red, actualiza sola, sin que la persona tenga que tocar nada.
- Accesibilidad: respeta el tamaño de letra del sistema hasta el 200 % sin cortar texto (nada de alturas fijas); cada control con su nombre para VoiceOver y TalkBack; cada fila se lee como una sola frase; objetivos táctiles de al menos 44 × 44 pt en iOS y 48 × 48 dp en Android; contraste de 4,5:1, también en modo oscuro.
- Fechas y dinero con el formato de la persona (es-EC: «14 oct 2026», «$173,70»), a partir de los campos de la API, sin sumar montos en el teléfono.

Restricciones: la pantalla solo dibuja el estado que le da su ViewModel; nada de fetch ni de base de datos en la vista.
Terminado: pruebas del ViewModel para los cinco estados (incluidos un 503 y la falta de red), una prueba de interfaz que cuenta las filas con la API simulada del curso, y una captura de la pantalla con la letra al 200 %.
```

El corazón del prompt son los **cinco estados**. La web tiene cuatro (cargando, con datos, vacío y error); el teléfono suma uno, **sin conexión**, que no es un error más sino un estado normal: el ascensor, el metro, el modo avión. El prompt no dice «maneja los estados»: dice qué texto lleva cada uno, porque «maneja los errores» produce un `catch` que escribe en la consola, y «muestra “No pudimos cargar tus pedidos.” con el código para soporte» produce una pantalla. El código para soporte es el `traceId` de la API, el que Renata le dicta al equipo de atención y que lleva a Diego Paz a la línea exacta del registro del servidor.

*Diagrama: **Los cinco estados de «Mis pedidos» y qué los mueve.** A la izquierda, «abrir la pantalla o volver la red» lleva a cargando («Cargando tus pedidos…», anunciado por el lector). De cargando salen cuatro flechas: 200 con pedidos lleva a lista; 200 con `data: []` lleva a vacío; 429 o 503 llevan primero a un rombo «¿menos de 2 reintentos?», que vuelve a cargando después de 1 s o 2 s, y cuando dice que no, y siempre con un 4xx, la flecha va a error (mensaje, código para soporte y «Reintentar»); sin red, la flecha va a sin conexión, que muestra la última copia guardada con su fecha. Desde error, «Reintentar» vuelve a cargando; desde sin conexión, el aviso del sistema de que volvió la red vuelve a cargando solo. Debajo de cada estado, la prueba que lo vigila.* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/11-prompts-movil-produccion.html#11-diagrama-3))

La **accesibilidad** del prompt son números que se pueden comprobar. Los objetivos táctiles salen de las guías de cada plataforma: la de interfaz de Apple da 44 × 44 pt como tamaño de un control en iOS (y 28 × 28 pt como mínimo), y la de Android recomienda al menos 48 × 48 dp. «Cada fila se lee como una sola frase» evita que el lector de pantalla anuncie «59521», «entregado» y «173,70» como tres elementos sueltos que hay que recorrer uno por uno. Y «nada de alturas fijas» es la forma concreta de pedir que la pantalla aguante la letra al 200 %: la fila de 48 px de la demo es justo lo que corta el texto.

Los **textos traducibles** van en un archivo aparte, y las fechas y el dinero, con el formato de la persona: es el `Intl` de la web, el `formatted()` de Swift o el `NumberFormat` de Android. La demo pega un signo de dólar delante del texto de la API y deja el punto decimal; la versión de producción usa `Intl.NumberFormat` con `es-EC` y muestra `$173,70`.

Al revisar la respuesta, busca tres trampas. Un estado sin conexión que en realidad es el de error con otro texto: sin copia guardada, no sirve de nada. Un indicador de carga que gira para siempre cuando la red se corta a la mitad. Y un botón que solo tiene un ícono, que el lector anuncia como «botón», sin más.

## Prompt para los datos: caché local, sincronización, reintentos y conflictos

La pantalla depende de una pieza que nadie ve: el repositorio. El capítulo 7 lo armó a mano; este prompt lo pide.

### Prompt para la IA: Prompt para el repositorio de pedidos

```
Contexto: sigue AGENTS.md. El contrato es el de la API de pedidos (lineamientos de referencia): éxito en {"data": ...}, listas con {"meta": {"limite", "siguienteCursor"}}, errores con {"error": {"codigo", "mensaje", "detalles"?}, "traceId"}.

Objetivo: el repositorio de pedidos con la base local como fuente de verdad.
1. La pantalla lee siempre de la base local (SQLite, Room, Core Data o IndexedDB según la plataforma) y se actualiza cuando la base cambia. La red solo llena la base.
2. Cada copia guardada lleva la fecha en que se guardó, para mostrar «Datos guardados el …».
3. Reintentos: solo 429 y 503, como mucho dos, esperando lo que diga Retry-After o 1 s y 2 s. Sin red no se insiste en bucle: se muestra la copia guardada y se vuelve a pedir cuando el sistema avisa que volvió la red. Un 4xx no se reintenta nunca.
4. Los envíos (crear el pedido 60234 con canal "app", cancelar) van a una cola de cambios pendientes que se vacía al volver la red, en orden, cada uno con su Idempotency-Key, la misma en cada reintento. Un pedido no se crea dos veces aunque la respuesta se pierda.
5. Conflictos: si el servidor responde 409 al vaciar la cola, el servidor gana y la persona ve un aviso con el motivo; nunca se descarta un cambio en silencio.
6. Si la plataforma es la PWA: un Service Worker que guarda la app con «primero la caché» para que abra sin red.

Restricciones: el error que ve la persona sale del campo codigo del error, nunca del texto del mensaje del servidor.
Terminado: pruebas del repositorio con la red cortada, con un 503 seguido de un 200, con una respuesta perdida (la misma clave dos veces da un solo pedido) y con un 409 al sincronizar.
```

El punto 3 tiene una regla propia del teléfono. Un asistente que aprendió los reintentos en la web los aplica también a la falta de red, y el resultado es una pantalla que se queda «cargando» varios segundos en el metro antes de mostrar lo que ya tenía guardado, mientras gasta batería en intentos inútiles. Sin red, la app muestra la copia y espera el aviso del sistema de que la red volvió. Los reintentos quedan para lo que sí puede mejorar en un segundo: un 503 o un 429.

El punto 4 es la idempotencia de [«Backend y APIs», capítulo 16](https://aaramirez.github.io/backend/16-idempotencia.html), vista desde un teléfono que pierde respuestas. Renata crea el pedido 60234 en el ascensor, la petición llega al servidor y la respuesta se pierde. Al volver la señal, la cola reenvía con **la misma** clave, y la API devuelve la respuesta guardada en lugar de crear otro pedido. Si el asistente genera una clave nueva en cada intento, Renata termina con dos cafeteras.

El punto 5 es el de los conflictos del capítulo 7. La regla que elige el prompt (gana el servidor y se avisa) es una de las tres que vio ese capítulo; lo importante es que el prompt elija una, porque sin ella el asistente suele escribir la que descarta el cambio sin decir nada.

*Diagrama: **La pantalla lee de la base; la red solo la llena.** De izquierda a derecha: la pantalla «Mis pedidos», el ViewModel, el repositorio y, a su derecha, dos cajas: la base local del teléfono (arriba) y la API de pedidos (abajo). Flechas de lectura: la pantalla observa al ViewModel, que observa la base. Flechas de escritura: el repositorio pide a la API y guarda en la base con la fecha. Debajo del repositorio, la cola de cambios pendientes con el pedido 60234 y su `Idempotency-Key`, que se vacía hacia la API al volver la red. Debajo de la API, en naranja: «429 o 503: hasta 2 reintentos; sin red: esperar el aviso del sistema; 409: gana el servidor y se avisa».* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/11-prompts-movil-produccion.html#11-diagrama-4))

## Prompt para la seguridad: almacenamiento seguro, OAuth con PKCE y ningún secreto dentro del paquete

### Prompt para la IA: Prompt para la seguridad de la app

```
Contexto: sigue AGENTS.md. El proveedor de identidad de la tienda acepta OAuth 2.0 con código de autorización y PKCE (RFC 7636) para clientes públicos.

Objetivo: el inicio de sesión y el manejo de credenciales de la app.
1. Iniciar sesión con OAuth y PKCE en el navegador del sistema (ASWebAuthenticationSession en iOS, Custom Tabs en Android), nunca en un WebView propio y nunca pidiendo la clave en un formulario de la app. code_challenge_method S256 y un parámetro state que se comprueba a la vuelta.
2. El token de acceso y el de refresco se guardan en el almacenamiento seguro del sistema (Keychain en iOS, Keystore en Android); nunca en UserDefaults, SharedPreferences, localStorage ni en registros.
3. Ningún secreto dentro del paquete: ni claves de API privadas, ni el secreto de un cliente, ni contraseñas de prueba. Lo que la app necesita conocer se configura por entorno; lo que debe ser secreto vive en el servidor.
4. Cerrar sesión borra los tokens y la copia local de los pedidos.
5. Desbloqueo con biometría opcional: solo protege el acceso al token guardado; el servidor no se entera de la huella ni de la cara.

Restricciones: nada de desactivar la validación de certificados, ni siquiera en desarrollo; si hace falta, usa la configuración de red de depuración de la plataforma.
Terminado: una prueba que comprueba el code_verifier y el code_challenge con el ejemplo del apéndice B del RFC 7636; una búsqueda en el paquete armado que no encuentra «secreto», «password» ni «api_key»; y una lista de lo que revisaste contra MASVS-STORAGE y MASVS-AUTH.
```

Cada punto es una sección del capítulo 9 convertida en una orden, y cada uno corrige lo que un asistente hace por costumbre. Por costumbre, un inicio de sesión es un formulario con usuario y clave, que la app manda a la API: el prompt pide en cambio **PKCE** (*Proof Key for Code Exchange*, prueba de clave para el intercambio de código), que deja a la app sin ver nunca la clave de Renata. Por costumbre, el token se guarda donde es más fácil, en las preferencias. Y por costumbre, una clave de API va en una constante del código, donde cualquiera que abra el paquete la encuentra, como mostró el laboratorio del capítulo 9. OAuth y JWT a fondo están en [«Backend y APIs», capítulo 11](https://aaramirez.github.io/backend/11-autenticacion.html).

El criterio de terminado pide comprobaciones que no dependen de la palabra del asistente. El **apéndice B del [RFC 7636](https://www.rfc-editor.org/rfc/rfc7636)** trae un ejemplo con su `code_verifier` y el `code_challenge` que debe salir de él: una prueba que los compara demuestra que el cálculo está bien sin necesitar un servidor. La búsqueda en el paquete armado encuentra el secreto que el código fuente esconde en un archivo de configuración. Y la lista contra **MASVS** (*Mobile Application Security Verification Standard*, estándar de verificación de seguridad de aplicaciones móviles de OWASP) nombra dos de sus ocho grupos: el almacenamiento (STORAGE) y la autenticación (AUTH).

La restricción también tiene su historia. Cuando la conexión con el servidor de desarrollo falla por el certificado, la salida rápida que aparece en muchas respuestas es aceptar cualquier certificado. Si esa línea se cuela en la versión que va a la tienda, deja la app abierta a un intermediario.

## Prompt para calidad y publicación: pruebas, reportes de fallos, analítica, permisos justificados y ficha de la tienda

### Prompt para la IA: Prompt para calidad y tienda

```
Contexto: sigue AGENTS.md. La app va a App Store y a Google Play.

Objetivo: dejar la app lista para la revisión de las tiendas.
1. Pruebas: unitarias de los ViewModel y repositorios (estados, sin red, errores), de interfaz para el flujo «abrir mis pedidos y ver el 59521», y de accesibilidad automáticas donde la plataforma las tenga.
2. Reportes de fallos y analítica: un servicio de reportes de fallos y eventos mínimos (pantalla vista, pedido creado), sin datos personales en los eventos, con el consentimiento que pida la ley y declarados en la información de privacidad de cada tienda.
3. Permisos: la app de la tienda solo pide notificaciones. Se piden en contexto (después del primer pedido, no al abrir), con un texto que explica para qué («Te avisamos cuando tu pedido salga»), y la app funciona igual si la persona dice que no.
4. Cuenta: si la app permite crear una cuenta, también permite borrarla desde la app (y Google Play pide además un enlace web para pedirlo).
5. Revisión: una cuenta de demostración con pedidos, el servidor de pruebas encendido y notas para quien revisa.
6. La ficha: descripción honesta, capturas de la app en uso (no del logo ni de la pantalla de inicio de sesión) y la información de privacidad (la de App Store y la sección Seguridad de los datos de Google Play) que coincide con lo que la app hace.

Terminado: una tabla con cada punto, dónde se cumple y cómo lo comprobaste. No digas que la app «pasará la revisión»: eso lo decide la tienda.
```

Este prompt es el que más depende de reglas escritas por otros, y por eso cada punto tiene una fuente. Las reglas de revisión de App Store piden que la app esté completa, sin contenido de relleno ni fallos evidentes, y que traiga una cuenta de demostración con el servidor encendido si tiene inicio de sesión (regla 2.1). Piden que la ficha refleje la app tal como es, con capturas de la app en uso y no del logo ni de la pantalla de inicio de sesión (2.3 y 2.3.3). Piden textos de propósito que expliquen con claridad para qué se usa cada dato (5.1.1). Y piden que, si la app permite crear una cuenta, permita también borrarla desde la app (5.1.1(v)). Google Play pide lo mismo sobre la cuenta y además un enlace web para pedir el borrado, según su política de datos del usuario, más la sección Seguridad de los datos de la ficha. El capítulo 10 recorre estas reglas con el viaje de la app a la tienda.

El punto 3 es el «pedir en contexto» del capítulo 6. Un asistente suele pedir todos los permisos al abrir la app, porque así lo hacen muchos ejemplos. El momento correcto para pedir las notificaciones es justo después del primer pedido, cuando «Te avisamos cuando tu pedido salga» tiene sentido para Renata.

La última línea repite la del capítulo 13 de «Frontend»: un asistente no puede saber si la app pasará la revisión, y el prompt le prohíbe por escrito decir que sí.

## Revisar lo generado en el simulador: la lista de criterios antes de subir a la tienda

Con los prompts, el asistente devuelve algo parecido a `ejemplos/produccion/`: parecido, no igual, y alguna respuesta olvidará un criterio aunque el prompt lo pida. El trabajo termina cuando cada criterio tiene una comprobación y esa comprobación pasa. La lista está en `cap11_prompts_movil_produccion/criterios.mjs`: diecinueve criterios, cada uno con qué se pide, cómo se comprueba en el simulador o en el emulador, qué prompt lo pide y, si falta, qué motivo de rechazo de las tiendas queda.

| Grupo | Criterios | Cómo se comprueba |
|---|---|---|
| Estructura | `estructura`, `api-objetivo` | el árbol de carpetas; el `targetSdk` en Gradle |
| Pantalla | `estados`, `letra`, `lector`, `toque`, `textos` | la API lenta, vacía y en 503; la letra al máximo; VoiceOver o TalkBack; el inspector de accesibilidad |
| Datos | `sin-conexion`, `reintentos`, `cola` | modo avión y volver a abrir; la API con `FALLAR=30`; un pedido creado sin red llega una sola vez |
| Seguridad | `token-seguro`, `pkce`, `sin-secretos` | el almacenamiento de la app en el emulador; el inicio de sesión en el navegador del sistema; una búsqueda en el paquete |
| Tienda | `permisos`, `borrar-cuenta`, `revision`, `ficha` | negar el permiso y seguir; borrar una cuenta de prueba; entrar con la cuenta de demostración desde una instalación limpia |
| Calidad | `fallos`, `pruebas` | un fallo provocado en una versión de prueba; romper un estado y ver una prueba en rojo |

`criterios.mjs` busca además, en el código de una pantalla web, una señal de cada criterio que se puede ver en el texto: que haya regiones con `role="status"` y `role="alert"`, que no haya alturas ni letras fijas en píxeles, que los textos estén en un objeto aparte. Es una revisión gruesa, a propósito: sirve para que ningún criterio se olvide, no para aprobar un cambio. Once de los diecinueve no tienen señal en el código de una pantalla, y se revisan a mano.

> **Laboratorio interactivo: Criterios de la tienda: marca lo que generó cada prompt y mira los motivos de rechazo que quedan**
>
> Elige qué prompts usaste (el corto, el archivo de instrucciones y los cinco por pieza) y la tabla marca los criterios que cada uno pide. Después desmarca los que el asistente olvidó aunque el prompt los pidiera, como pasa en la revisión de verdad. A la derecha, la revisión simulada de App Store y Google Play muestra los motivos de rechazo que quedan, con el número de su regla, y debajo, los problemas que ninguna tienda rechaza pero que tus usuarios sí notarían.
>
> Prompts que usaste:
>
> Se usa en la página: https://aaramirez.github.io/aplicaciones-moviles/11-prompts-movil-produccion.html#11-lab-2

Fíjate en lo que muestra el laboratorio cuando todos los motivos de rechazo desaparecen: pueden quedar la pantalla sin conexión, la letra que no crece y el lector que no entiende las filas. **Las tiendas revisan reglas, no la experiencia.** Una app puede entrar a la tienda y quedarse en blanco en el metro. Por eso la lista tiene criterios que ninguna tienda pide.

*Diagrama: **El ciclo de pedir, generar y revisar una pantalla.** Un círculo de cinco pasos en el sentido del reloj. ① Pedir: el prompt de la pieza, con `AGENTS.md` detrás. ② Generar: el asistente devuelve la pantalla y dice «listo». ③ Revisar con la lista: `criterios.mjs` marca lo que falta. ④ Comprobar en el simulador: la API caída, el modo avión, la letra al 200 %, el lector de pantalla y las pruebas; en naranja, «la tienda revisa reglas, no la experiencia». ⑤ Volver a pedir lo que falta, citando el criterio y lo que se vio. Del paso ④ sale una flecha verde hacia afuera: «todo pasa y se leyó el código: a la tienda». En el centro: «el asistente no supone los criterios: se piden por escrito y se comprueban».* ([ver el diagrama](https://aaramirez.github.io/aplicaciones-moviles/11-prompts-movil-produccion.html#11-diagrama-5))

El asistente mismo puede ayudar a revisar, con un prompt que le pida contrastar lo que escribió con la lista **sin cambiar nada** (`prompts/06-revisar.txt`). La respuesta no se cree a ciegas, pero ordena la revisión. Y la última comprobación es la de siempre: rompe el código a propósito y mira si algo se pone rojo. Si quitas el estado sin conexión y ninguna prueba falla, ese criterio no tiene quien lo vigile.

### Práctica (en el navegador): Pide «Mis pedidos» a un asistente y córrela sin red

Vas a pedirle a un asistente de IA (el que uses; si no usas ninguno, escríbela tú) la pantalla «Mis pedidos», y a correrla sin red. Hay dos caminos: la PWA en Chrome, que solo necesita el proyecto, o la app de tu plataforma en el emulador, si tienes Android Studio. Primero, mira las dos versiones del capítulo. Desde la carpeta `tienda-movil`, en dos terminales:

```
npm run api
npm run servir -- cap11_prompts_movil_produccion
```

1. Abre `http://localhost:5173/ejemplos/demo/` y `http://localhost:5173/ejemplos/produccion/` con la barra de dispositivos (*Device Toolbar*) de las DevTools. En cada una, elige «Sin conexión» en la pestaña Red (*Network*) y recarga; vuelve a «Sin limitación».
2. Copia en el asistente el contenido de `cap11_prompts_movil_produccion/prompts/07-practica-pwa.txt` (si es un chat que no ve tus archivos, pega antes `AGENTS.ejemplo.md` y `comun/api.js`). Pon lo que te devuelva en `cap11_prompts_movil_produccion/practica/`: `index.html`, `mis-pedidos.js` y `sw.js`.
3. Abre `http://localhost:5173/practica/`, deja que cargue una vez con red y repite el paso 1: «Sin conexión» y recarga.
4. Detén la API (Ctrl+C), arráncala con todas sus respuestas en 503 y recarga la práctica:

```
# Windows (PowerShell)
$env:FALLAR="100"; npm run api

# macOS y Linux
FALLAR=100 npm run api
```

5. Corre la revisión de tu carpeta y compárala con la de las dos versiones:

```
node cap11_prompts_movil_produccion/criterios.mjs practica
node cap11_prompts_movil_produccion/criterios.mjs
```

6. Si tienes Android Studio, haz lo mismo con el prompt `02-pantalla-mis-pedidos.txt` y tu plataforma: la API de tu computadora está en `http://10.0.2.2:8000` desde el emulador, y el modo avión se activa en los ajustes rápidos del teléfono virtual.

**Qué observar:** sin red, la demo muestra la página de Chrome «Sin conexión a Internet» (no tiene Service Worker), y la versión de producción abre igual, con «Sin conexión. Datos guardados el …» y la última lista, empezando por el 59521 (Entregado, 14 oct 2026, $173,70). Con la API en 503, la demo se queda con la barra y el botón ⟳, sin decir nada, y producción muestra «No pudimos cargar tus pedidos.» con el código para soporte después de dos reintentos. El segundo comando del paso 5 imprime `cumple 1 de 8` para la demo y `cumple 8 de 8` para producción. Con tu pantalla, anota **qué estados mostró la primera respuesta sin que se los pidieras de nuevo y cuáles tuviste que pedir**: los que más se escapan suelen ser el sin conexión con copia guardada, la actualización sola al volver la red y el nombre accesible de cada botón. El resultado depende del asistente y del día; lo que decide es lo que ves en el teléfono simulado. En PowerShell, cierra la terminal de la API o corre `Remove-Item Env:FALLAR` antes de volver a la API normal.

> **En la práctica.** En un equipo que ya trabaja así, el archivo de instrucciones vive en el repositorio de la app y se revisa como cualquier código, y los prompts por pieza se guardan juntos y se mejoran cada vez que un asistente olvida algo. La integración continua corre en cada cambio, lo haya escrito una persona o un asistente, las pruebas de los estados y del sin conexión, y una búsqueda de secretos en el paquete armado. Antes de cada envío a la tienda, alguien recorre la lista de criterios en un teléfono real o en el emulador: modo avión, letra al máximo, lector de pantalla y la cuenta de demostración desde una instalación limpia. Y la versión nueva sale por etapas, como en el capítulo 10, con el reporte de fallos a la vista.

## Lo que te llevas

**Una pantalla no está terminada hasta que funciona sin red, con letra grande y ante un error del servidor.** Un prompt corto da una demo que se ve bien en el simulador con buena señal y se rompe, calla o deja fuera a alguien en cuanto algo cambia. Cada pieza se pide por escrito. El archivo de instrucciones dice lo que vale siempre, con la plataforma como única sección que cambia. El prompt del esqueleto fija módulos, enlaces profundos, inyección de dependencias, entornos y el `targetSdk`. El de la pantalla nombra los cinco estados con su texto y la accesibilidad con números. El de los datos pone la base local como fuente de verdad, separa los reintentos de la falta de red y exige la misma clave de idempotencia en cada reintento. El de seguridad pide PKCE en el navegador del sistema, tokens en Keychain o Keystore y ningún secreto en el paquete. El de calidad y tienda cita las reglas de revisión con su número. Al final, diecinueve criterios con su comprobación, y la lección que deja el laboratorio: las tiendas revisan reglas, no la experiencia. Ese es el cierre del curso: la app de la tienda, que empezó como una decisión entre cuatro enfoques, termina como algo que se puede describir, pedir, construir y comprobar por escrito.

## Pruébate

### Pruébate

- **¿Por qué la demo queda en blanco con un 503 si con datos funcionaba?**
  Respuesta: Porque no mira si la respuesta fue un error: lee `json.data` de un cuerpo de error, recibe `undefined` y el `map` rompe. El prompt corto nunca habló de errores.
- **¿Qué estado tiene una pantalla del teléfono que no tiene una de la web?**
  Respuesta: Sin conexión: mostrar la última copia guardada con su fecha, o decir que todavía no hay copia, y actualizarse sola al volver la red.
- **¿Por qué el prompt de datos no reintenta cuando no hay red?**
  Respuesta: Porque sin red un reintento no sirve y gasta batería, y deja la pantalla cargando en lugar de mostrar la copia. Se espera el aviso del sistema de que volvió la red; los reintentos quedan para 429 y 503.
- **¿Por qué el esqueleto pide `10.0.2.2` en el emulador de Android?**
  Respuesta: Porque es el alias que el emulador usa para la interfaz de bucle local de la computadora; `localhost` dentro del emulador es el propio teléfono virtual.
- **¿Qué comprueba la prueba que pide el prompt de seguridad con el apéndice B del [RFC 7636](https://www.rfc-editor.org/rfc/rfc7636)?**
  Respuesta: Que el `code_challenge` calculado a partir del `code_verifier` de ejemplo coincide con el del RFC: el cálculo de PKCE está bien sin necesitar un servidor.
- **Si una app pasa la revisión de App Store y de Google Play, ¿ya está lista?**
  Respuesta: No necesariamente: las tiendas revisan reglas (cuenta de demostración, borrado de la cuenta, permisos, ficha), no si la pantalla funciona sin red o con la letra grande.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un manifiesto de privacidad de Apple y qué relación tiene con las bibliotecas de terceros que agrega un asistente?
   Pista: busca «privacy manifest files» en developer.apple.com.
2. ¿Cómo prueba Android la accesibilidad de forma automática, y qué revisa el Accessibility Scanner que una prueba no ve?
   Pista: busca «Accessibility Test Framework for Android».
3. ¿Qué es Dynamic Type en iOS y cuántos tamaños de letra ofrece, incluidos los de accesibilidad?
4. ¿Cómo funcionan los servicios de reportes de fallos en el teléfono, y qué es un archivo de símbolos (dSYM o mapping) para leer una traza ofuscada?
   Pista: busca «symbolicate crash reports» y «ProGuard mapping file».
5. ¿Qué es el *Model Context Protocol* y cómo podría un agente manejar un emulador para comprobar la app por su cuenta?
   Pista: busca «Model Context Protocol mobile emulator».

## Para saber más

### Para saber más

- [AGENTS.md](https://agents.md/) · el sitio del formato abierto de archivos de instrucciones para agentes de código, en inglés
- [App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/) · las reglas de revisión de Apple que cita el prompt de calidad y tienda, en inglés
- [Requisito de nivel de API objetivo](https://developer.android.com/google/play/requirements/target-sdk) · la página de Android con el targetSdk que exige Google Play y sus fechas, en inglés
- [Make apps more accessible](https://developer.android.com/guide/topics/ui/accessibility/apps) · la guía de Android con los objetivos de 48 × 48 dp y el contraste, en inglés
- [RFC 7636: Proof Key for Code Exchange](https://www.rfc-editor.org/rfc/rfc7636) · el estándar de PKCE, con el ejemplo del apéndice B, en inglés
- [OWASP MASVS](https://mas.owasp.org/MASVS/) · el estándar de verificación de seguridad de apps móviles y sus ocho grupos, en inglés
