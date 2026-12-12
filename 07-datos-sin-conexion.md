---
titulo: "Datos en el móvil: almacenamiento, offline-first y sincronización"
curso: "Aplicaciones móviles"
posicion: "Capítulo 07 de 11"
url: https://aaramirez.github.io/aplicaciones-moviles/07-datos-sin-conexion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
