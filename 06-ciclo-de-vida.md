---
titulo: "Ciclo de vida, permisos y notificaciones"
curso: "Aplicaciones móviles"
posicion: "Capítulo 06 de 11"
url: https://aaramirez.github.io/aplicaciones-moviles/06-ciclo-de-vida.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
