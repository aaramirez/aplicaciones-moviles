---
titulo: "Tabla de contenido"
curso: "Aplicaciones móviles"
url: https://aaramirez.github.io/aplicaciones-moviles/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
