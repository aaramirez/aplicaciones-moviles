---
titulo: "Prompts para generar una app móvil de producción"
curso: "Aplicaciones móviles"
posicion: "Capítulo 11 de 11"
url: https://aaramirez.github.io/aplicaciones-moviles/11-prompts-movil-produccion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
