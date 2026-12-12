---
titulo: "Multiplataforma: Flutter, React Native, Kotlin Multiplatform y .NET MAUI"
curso: "Aplicaciones móviles"
posicion: "Capítulo 04 de 11"
url: https://aaramirez.github.io/aplicaciones-moviles/04-multiplataforma.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
