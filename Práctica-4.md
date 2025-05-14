# Práctica 4: Chat Home

![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P4/wiki/LTAW_p4.jpg?raw=true)

# Índice
* [Especificaciones](https://github.com/myTeachingURJC/2024-2025-LTAW/wiki/L11:-Practica-4_1)

* [Manual de Usuario](#Manual-de-Usuario)
  * [Requisitos](#Requisitos)
  * [Dependencias](#dependencias)
  * [Puesta en marcha](#puesta-en-marcha)
  * [Uso de la interfaz](#uso-de-la-interfaz)

* [Documentación Técnica](#Documentación-Técnica)
  * [Estructura del Proyecto](#estructura-del-proyecto)
  * [Resumen del funcionamiento general](#resumen-del-funcionamiento-general)
  * [Seguridad](#consideraciones-de-seguridad)
  * [Integración de _Electron_](#integración-de-electron)
  * [Interfaz gráfica del servidor](#interfaz-gráfica-del-servidor)
  * [Modificación de `server.js`](#serverjs)
  * [Empaquetado](#empaquetado)

* [Mejoras](#mejoras)
* [Licencia](#Licencia)

---
## Manual de Usuario

### Requisitos
Para poder ejecutar el **servidor** de _**GalactiChat**_ de forma **nativa** correctamente, es necesario cumplir con los siguientes **requisitos**:

- Tener instalado [_`Node.js`_](https://nodejs.org/es/download). Este proyecto se ha desarrollado usando la **versión** _`v22.14.0`_. Para verificar la versión, se ejecuta en la terminal: ```node -v```. Además, habrá que tener instaladas todas las _librerías_/_módulos_/[**dependencias**](#dependencias)

- Tener instalado algún **editor de código**, como [_**Visual Studio Code**_](https://code.visualstudio.com/download).

- Acceder a los **ficheros** del proyecto. Se puede hacer de dos formas:

   1. **Descargando** la carpeta [_`P4`_](https://github.com/dsanta2021/LTAW-Practicas/tree/main/P4) que contiene todos los archivos necesarios, como el 
   fichero principal, `main.js` o la carpeta `public`, donde están los archivos que le dan lógica al chat.

   2. **Clonando** el [_repositorio_](https://github.com/dsanta2021/LTAW-Practicas). Dentro del mismo, se trabaja con los archivos dentro de la carpeta 
   **P4**.

### Dependencias
Este proyecto depende directamente de varias **dependencias**:

- `express`: _Servidor web_ para la API y _archivos estáticos_.
- `socket.io`: _Comunicación_ en tiempo real entre _clientes y servidor_.
- `colors`: _Coloreado de logs_ en consola.
- `qrcode`: Generación de _códigos QR_ para acceso rápido.
- `electron`: _Motor_ de la _aplicación_ de _escritorio_.
- `electron-builder`: _Empaquetado_ de la _app_.

> [!NOTE]  
> Si es la **primera** vez **arrancando** el proyecto es **necesario instalar** todas las **dependencias**. Una forma de instalar estas **dependencias** es mediante el comando `npm install`, desde la carpeta del proyecto. Este comandando accederá al _fichero_ `package.json` e instalará las dependencias especificadas ahí.

### Puesta en marcha

Para hacer _funcionar_ el proyecto y ver la **interfaz** del **servidor** hay dos formas:

#### 1. Ejecutar en modo desarrollo (`npm start`)

   1. Desde una **terminal**, ya sea la de _Linux_, _Windows_ o _Visual Studio Code_, accede a la carpeta del proyecto, la **carpeta P4**.

   2. Si es la **primera** vez que se **arranca** el proyecto hay que **instalar** todas las **dependencias** mediante el comando `npm install`.

   3. Tras tener las [**dependencias**](#dependencias) _instaladas_, ejecutar el comando `npm start`

      ![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P4/wiki/start_nmp.png?raw=true)

#### 2. Empaquetar la aplicación

   1. Desde una **terminal**, ejecutar el comando `npm run dist`. Por ejemplo, para _Linux_ se vería algo como esto:

      ![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P4/wiki/npm_run_dist.png?raw=true)

   2. Una vez haya acabado el proceso anterior, se habrá creado un **ficheros ejecutable** para tu _sistema operativo_ (solo válido para _Linux_ y _Windows_). 

      ![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P4/wiki/app_local_linux.png?raw=true)

   3. Por último, solo es necesario **abrir** este archivo haciendo _click_ en él. 

   > [!Important]  
   > Este paso solo es necesario hacerlo **una vez**. Una vez se haya creado el **archivo ejecutable**, se puede **abrir** la _interfaz_ del _servidor_ haciendo _click_ en este _fichero ejecutable_ siempre que se quiera.


Da igual la forma de poner en marcha el proyecto, el resultado es el mismo: ver la **interfaz gráfica** del **servidor** de _**GalactiChat**_ de forma **nativa**.

![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P4/wiki/interfaz_principal.png?raw=true)

Se puede **acceder al chat** como usuario introduciendo la _**URL**_ en  un navegador o escaneando el código **QR**. De cualquiera de estas maneras se llevará al usuario a la [**página de inicio**](https://github.com/dsanta2021/LTAW-Practicas/wiki/Práctica-3#página-principal) del chat. 

### Uso de la interfaz
La **interfaz gráfica** del **servidor** de _**GalactiChat**_ permite al _administrador_ o _usuario_ **ver** y **controlar** el estado del servidor de chat de forma visual y sencilla. Desde esta interfaz se puede:

- **Consultar** las versiones de _Node.js_, _Electron_ y _Chrome_ utilizadas por la aplicación.
- Ver el **número de usuarios conectados** en tiempo real.
- Visualizar la **dirección IP local** y el **código QR** para que otros dispositivos puedan **conectarse** fácilmente al chat desde la red local.
- **Enviar** _mensajes de prueba_ al chat.
- **Ver** los **mensajes** de los diferentes **chats**.
- Mostrar **información** detallada del **sistema** (memoria, directorios, usuario, etc.) en una ventana emergente.

---
## Documentación Técnica

### Estructura del Proyecto
La **estructura** del proyecto está organizada dentro de la **carpeta P4**. A continuación, se detalla la disposición de archivos y carpetas:

```
P4/
├── main.js                    # Proceso principal de Electron (lógica de arranque y ventana)
├── index.html                 # Interfaz gráfica del servidor (ventana Electron)
├── render.js                  # Lógica de la interfaz gráfica (renderizado y eventos)
├── package.json               # Configuración, scripts y dependencias del proyecto
├── public/
│   ├── server.js              # Servidor principal Node.js (Express + Socket.io)
│   ├── css/                   # Archivos de estilo CSS
│   │   └── styles_index.css   # Estilos CSS para la interfaz gráfica
│   ├── img/                   # Imágenes utilizadas en la interfaz (iconos, fondo, etc.)
│   ├── js/                    # Scripts del JavaScript
│   │   └── client.js          # Lógica del cliente web del chat
│   ├── json/                  # Archivos de datos en formato JSON
│   │   └── users.json         # Base de datos de usuarios (formato JSON)
│   └── audio/                 # Archivos de audio para notificaciones
```

El proyecto está **estructurado** en varias _carpetas_ y _archivos_ para mantener una organización clara y facilitar el desarrollo y mantenimiento. Esta organización permite separar de manera eficiente la parte de _Electron_, la lógica del **cliente** y **servidor**, los archivos de **estilo**, los _scripts_ adicionales, los **recursos multimedia** y la **base de datos**. Parte de la estructura de proyecto de la [**práctica 3**](https://github.com/dsanta2021/LTAW-Practicas/wiki/Práctica-3#estructura-del-proyecto). Las novedades de esta estructura son:

#### 🖥️ Raíz del proyecto (`P4/`)
Contiene:
- `main.js`: **Proceso principal** de _Electron_. Lanza el servidor _Node.js_ como **proceso hijo**, crea la _ventana principal_, gestiona la _comunicación_ entre procesos y la integración con la **interfaz gráfica**.

- `index.html`: Página **_HTML_** que define la **interfaz gráfica** del servidor de chat, renderizada en la ventana de _Electron_.

- `render.js`: Script que gestiona la **lógica de la interfaz gráfica**: recibe _eventos_, actualiza la _UI_, muestra _información del sistema_ y gestiona la _interacción_ con el usuario.

- `package.json`: Archivo de **configuración del proyecto**. Define las _dependencias_, scripts de `npm`, configuración de `electron-builder` y metadatos del proyecto.

#### 📂​ Carpeta public (`P4/public`)
Carpeta que contiene el **servidor** y el **cliente**, así como **todos su recursos** usados en la aplicación web del chat.

##### 🎨 CSS (`/public/css/`)
Contiene las **hojas de estilo** que definen la _apariencia visual_ de las diferentes páginas. como novedad, se ha creado

- `styles_index.css`: **Estilos** para la **interfaz gráfica** del servidor.

##### 🖼️ Imágenes (`public/img/`)
Carpeta destinada a almacenar los **recursos gráficos** utilizados en el proyecto:

##### 📝 JavaScript (`public/js/`)
Contiene los scripts **_JavaScript_** que proporcionan funcionalidades:

📦 Base de datos (public/json/)
Contiene **ficheros _JSON_**:

##### 🔊 Audios (`public/sounds/`)
Carpeta destinada a almacenar los **recursos de audio** utilizados en el proyecto:

---
### Resumen del funcionamiento general
_**GalactiChat**_ usando **_Electron_ **es una **evolución** del _proyecto original_ [**_GalactiChat_**](https://github.com/dsanta2021/LTAW-Practicas/wiki/Práctica-3/), donde se **añade** una _interfaz gráfica_ de administración y monitorización del _servidor_ de chat gracias a _Electron_.
El **chat** sigue _funcionando_ bajo una arquitectura **cliente-servidor** basada en _Node.js_, _Express_ y _Socket.io_, permitiendo la comunicación en tiempo real entre múltiples usuarios conectados desde diferentes dispositivos.
La **principal novedad** es la integración de _Electron_ para proporcionar una experiencia de **escritorio** y una **interfaz** visual para la gestión y monitorización del servidor.

---
### Consideraciones de seguridad
- **Política CSP**:

   Se aplica una política de _**Content Security Policy**_ estricta para _evitar la ejecución_ de scripts o estilos no autorizados y _restringir_ la 
   carga de imágenes a recursos locales y data `_URLs_`.

- **Recursos locales**:

   Todas las _imágenes_ y _scripts_ **deben estar** en el _propio proyecto_ o ser generados como data URLs.

---
### Integración de _Electron_

#### Estructura de la aplicación _Electron_

- `main.js`: Proceso principal de _Electron_. Lanza el servidor _Node.js_ como **proceso hijo**, crea la **ventana principal** y **gestiona** la _comunicación_ entre procesos.
- `index.html`: **Estructura** de la **interfaz gráfica** del servidor, renderizada en la ventana de _Electron_.
- `render.js`: Script de **renderizado** que gestiona la **lógica de la interfaz**, la _**comunicación** con el proceso principal_ y la _**actualización** dinámica de la UI_.
- `server.js`: Servidor web del chat _modificado_ para poder usar _Electron_.

#### Proceso de arranque

##### 1. Lanzamiento de Electron
- Al **ejecutar** `npm start` o **abrir** la _app empaquetada_, _Electron_ ejecuta `main.js`.

##### 2. Creación de la ventana
- Se crea una _instancia_ de `BrowserWindow` con un tamaño fijo y **sin barra de menú**, cargando `index.html` como **interfaz**.

##### 3. Lanzamiento del servidor
- El **servidor** de chat (`public/server.js`) se lanza como **proceso hijo** mediante `child_process.fork`, funcionando de manera independiente pero comunicándose con _Electron_.

##### 4. Comunicación entre procesos
- El **servidor** envía **mensajes** al **proceso principal** de _Electron_ usando `process.send`.
- _Electron_ (_**proceso principal**_) **reenvía** estos mensajes a la **interfaz gráfica** mediante **_IPC_** (`win.webContents.send`).
- La **interfaz** puede **enviar comandos** al servidor (por ejemplo, enviar mensajes de prueba) usando _**IPC**_ (`ipcRenderer.send`).

##### 4. Cierre de la aplicación
Al **cerrar la ventana**, el **proceso principal** _mata_ el **proceso hijo** del servidor mediante el evento `window-all-closed` y _termina_ la aplicación limpiamente.


#### Comunicación entre procesos

##### _Electron_ Main ↔ Servidor (proceso hijo)
- **Envío de mensajes del servidor a _Electron_**

   El **servidor** utiliza `process.send(data)` para enviar **eventos** (por ejemplo, nuevos mensajes, cambios en el número de usuarios conectados) al 
   proceso principal de Electron.

- **Recepción y reenvío a la interfaz gráfica**

   El **proceso principal** escucha estos mensajes con `serverProcess.on('message', ...)` y los reenvía a la _ventana_ mediante 
   `win.webContents.send('server-data', data)`.

##### _Electron_ Main ↔ Render (interfaz gráfica)
- **IPC para acciones de usuario**

   La **interfaz gráfica** utiliza `ipcRenderer.send('evento', datos)` para **solicitar acciones** al proceso principal (por ejemplo, mostrar información 
   del sistema, enviar mensajes de prueba).

- **IPC para actualización de datos**
   El **proceso principal** responde con `win.webContents.send('evento', datos)`, permitiendo la **actualización** dinámica de la _interfaz_.

##### Ejemplo de flujo de datos
1. El usuario pulsa `Mostrar información del sistema` en la **interfaz**.
2. `render.js` envía `ipcRenderer.send('get-sys-info')` al _proceso principal_.
3. `main.js` recopila la **información del sistema** (memoria, usuario, etc.) y responde con `event.sender.send('sys-info', sysInfo)`.
4. `render.js` recibe el _evento_ `sys-info` y muestra los datos en el modal.

---
### Interfaz gráfica del servidor

#### Componentes principales de la UI

![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P4/wiki/interfaz_principal_partes.png?raw=true)

##### Panel de información
- Muestra **versiones** de _Node_, _Electron_ y _Chrome_, **número** de _usuarios conectados_, dirección **IP**, _**URL**_ y _**QR**_ para acceso al chat y botón para mostrar **información del sistema**.

##### Panel de pruebas:
- Permite **enviar** _mensajes de prueba_ al chat y _visualizar_ los _mensajes_ de los _usuarios_.

##### Modal de información del sistema:
- Ventana emergente que muestra detalles del sistema (usuario, plataforma, CPU, memoria, almacenamiento, etc.).

  ![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P4/wiki/info_sistema.png?raw=true)

#### Actualización en tiempo real
- Los **datos de usuarios conectados**, **mensajes** y **QR** se actualizan dinámicamente mediante eventos _**IPC**_.
- Al igual que con la _**URL**_, el **QR** se genera automáticamente al cargar la interfaz, usando la **IP** local y el **puerto** del servidor.

#### Funcionalidades exclusivas de la interfaz gráfica
- **Visualización de información del sistema**:
   Al pulsar el botón correspondiente, se muestra un modal con **información detallada del sistema**, obtenida mediante _Node.js_ (paquete `os`).

- **Generación y visualización de QR**:
   Mediante el módulo `qrcode`, se genera un **QR** con la _**URL**_ de _acceso al chat_, **permitiendo** a otros dispositivos **conectarse** fácilmente.

- **Envío de mensajes de prueba**:
   Permite comprobar el funcionamiento del **servidor** y la **comunicación** en tiempo real.

- **Modal para información avanzada**:
El **modal** se muestra sobre la interfaz principal, **bloqueando la interacción** hasta que se cierra, mejorando la experiencia de usuario y evitando cambios de tamaño en el panel principal.

---
### `server.js`
Ha sido necesario _modificar_ mínimamente el **servidor** del chat para poder usar _Electron_.

- **Soporte para proceso hijo**:
El **servidor** ahora _puede ejecutarse_ como **proceso hijo** de _Electron_, _enviando mensajes_ al **proceso principal** mediante la función `sendToElectron`, que no es más que una _función_ que usa `process.send` para enviar el mensaje correspondiente al _proceso principal_.

- **Envío de eventos relevantes**:
El **servidor** envía _eventos_ como nuevos mensajes, cambios en el _número de usuarios conectados_ y _mensajes de usuarios_ al proceso principal.

- **Recepción de comandos desde Electron**:
El **servidor** puede recibir comandos desde _Electron_ (por ejemplo, para enviar _mensajes de prueba_) mediante el _evento_ `process.on('message', ...)`.

- **Sincronización de estado**:
El **servidor** mantiene _sincronizado_ el estado de usuarios conectados y mensajes con la **interfaz gráfica**, permitiendo una monitorización en tiempo real.

---
### Empaquetado
_Electron_ permite crear **ficheros ejecutables** para las diferentes _plataformas_ (_Linux_, _Mac_, _Windows_) de manera sencilla. Para ello, es necesario usar el **paquete** [`electron-builder`](https://www.electron.build/).

- Lo único que hay que hacer es completar el fichero `package.json` añadiendo más información: 

   1. En el `devDependencies` hay que añadir el paquete `electron-builder`.

      ```json
      "electron-builder": "^26.0.12"
      ```

   2. En el apartado `scripts` hay que añadir **tres nuevos campos**, que son los necesarios para ejecutar `electron-builder` y generar el paquete.

      ```json
      "pack": "electron-builder --dir",
      "dist": "electron-builder",
      "postinstall": "electron-builder install-app-deps"
      ```

- Con estas dos modificaciones ya se puede hacer el **empaquetado**. Según se ha configurado en este proyecto se permite crear el empaquetado para _Linux_ como para _Windows_:

   - Al empaquetar para **_Windows_**, se genera un instalador `.exe` en la carpeta `dist/`.
   - Al empaquetar para **_Linux_**, se genera un archivo `.AppImage` en la carpeta `dist/`.

      ```json
      "build": {
        "appId": "galactichat-electron-app",
        "productName": "GalactiChat",
        "linux": {
          "target": ["AppImage"],
          "category": "Utility"
        },
        "win": {
          "target": ["nsis"]
        }
      }
      ```

---
## Mejoras
### 📂 _**Estructuración**_ del proyecto
Se ha [**organizado**](#estructura-del-proyecto) el proyecto en distintas **carpetas** y archivos bien diferenciados, separando la lógica del servidor, la interfaz gráfica y el uso de _Electron_, los recursos estáticos (CSS, imágenes, audio) y los scripts de cliente. Esto facilita el mantenimiento, la escalabilidad y la comprensión del código.

### 🎨 Mejora de la estructura y el estilo de la interfaz
La **interfaz gráfica** del servidor ha sido diseñada para ofrecer una experiencia moderna, clara y atractiva. Se han aplicado estilos **_CSS_** personalizados, _paneles informativos_, _modales_ y una _disposición visual_ que mejora la usabilidad y la administración del chat siguiendo un **tema galáctico**.

### 📦 Empaquetado de la aplicación para _Linux_ y _Windows_
Gracias a la integración con _Electron_ y `electron-builder`, la aplicación puede ser empaquetada y distribuida como instalador para _Windows_ (`.exe`) y como `AppImage` para _Linux_.

### 📱 Mostrar la _URL_ de conexión mediante código QR
La **interfaz gráfica** genera y muestra automáticamente un código **QR** con la _**URL**_ de conexión al chat. Así, los usuarios pueden escanear el **QR** desde sus dispositivos móviles y _acceder al chat_ de forma rápida.

### 🖥️ Mostrar más información del sistema
Se ha añadido una funcionalidad avanzada que permite **visualizar información** detallada del **sistema** desde la interfaz gráfica, incluyendo _arquitectura_, modelo de _CPU_, _memoria_, _usuario_, y _rutas de directorios_ relevantes. Esta información se muestra en un **modal**, permitiendo al administrador monitorizar el entorno de ejecución de forma cómoda y centralizada.

---
## Licencia
[![](https://raw.githubusercontent.com/dsanta2021/LTAW-Practicas/c350bc1d51084cee6a1cf4d64beeffb8600e0e4b/P0/P0-2/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en)