---
titulo: "Android nativo: Kotlin y Jetpack Compose"
curso: "Aplicaciones móviles"
posicion: "Capítulo 03 de 11"
url: https://aaramirez.github.io/aplicaciones-moviles/03-android.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
