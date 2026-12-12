---
titulo: "iOS nativo: Swift y SwiftUI"
curso: "Aplicaciones móviles"
posicion: "Capítulo 02 de 11"
url: https://aaramirez.github.io/aplicaciones-moviles/02-ios.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
