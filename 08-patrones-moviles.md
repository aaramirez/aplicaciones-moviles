---
titulo: "Patrones de arquitectura móvil"
curso: "Aplicaciones móviles"
posicion: "Capítulo 08 de 11"
url: https://aaramirez.github.io/aplicaciones-moviles/08-patrones-moviles.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
