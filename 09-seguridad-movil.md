---
titulo: "Seguridad móvil"
curso: "Aplicaciones móviles"
posicion: "Capítulo 09 de 11"
url: https://aaramirez.github.io/aplicaciones-moviles/09-seguridad-movil.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
