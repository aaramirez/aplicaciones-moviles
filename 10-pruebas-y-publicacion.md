---
titulo: "Pruebas y publicación"
curso: "Aplicaciones móviles"
posicion: "Capítulo 10 de 11"
url: https://aaramirez.github.io/aplicaciones-moviles/10-pruebas-y-publicacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
