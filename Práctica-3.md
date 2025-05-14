# Práctica 3: Chat

![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P3/wiki/LTAW_p3.jpg?raw=true)

# Índice
* [Especificaciones](https://github.com/myTeachingURJC/2024-2025-LTAW/wiki/L9:-Practica-3_1#práctica-3-especifiaciones)

* [Manual de Usuario](#Manual-de-Usuario)
  * [Requisitos](#Requisitos)
  * [¿Cómo hacer funcionar el proyecto?](#cómo-hacer-funcionar-el-proyecto)
  * [Acceso al Chat](#acceso-al-chat)
  * [Uso del chat](#uso-del-chat)
  * [Cierre del servidor](#cierre-del-servidor)

* [Documentación Técnica](#Documentación-Técnica)
  * [Estructura del Proyecto](#estructura-del-proyecto)
  * [Tecnologías Utilizadas](#tecnologías-utilizadas)
  * [Página Principal](#página-principal)
  * [Interfaz del Chat](#interfaz-del-chat)
  * [Flujo de Uso](#flujo-de-uso)
  * [Funcionamiento del Servidor](#funcionamiento-del-servidor)
  * [Funcionamiento del Cliente](#funcionamiento-del-cliente)

* [Mejoras](#mejoras)
* [Licencia](#Licencia)

---
## Manual de Usuario

### Requisitos
Para poder ejecutar _**GalactiChat**_ correctamente, es necesario cumplir con los siguientes **requisitos**:

- Tener instalado [_`Node.js`_](https://nodejs.org/es/download). Este proyecto se ha desarrollado usando la **versión** _`v22.14.0`_. Para verificar la versión, se ejecuta en la terminal: ```node -v```

- Tener instalado algún **editor de código**, como [_**Visual Studio Code**_](https://code.visualstudio.com/download).

- Acceder a los **ficheros** del proyecto. Se puede hacer de dos formas:

   1. **Descargando** la carpeta [_`public`_](https://github.com/dsanta2021/LTAW-Practicas/tree/main/P3/public) dentro de la carpeta **`P3`**, que 
   contiene todos los archivos necesarios.

   2. **Clonando** el [_repositorio_](https://github.com/dsanta2021/LTAW-Practicas). Dentro del mismo, se trabaja con los archivos dentro de la carpeta 
   **P3**.

### ¿Cómo hacer funcionar el proyecto?
Hay **tres formas** principales de ejecutar _**GalactiChat**_:

#### 1. Desde la línea de comandos (usando `node`)

1. Abre una **terminal** y accede a la carpeta _**public**_ dentro de la _carpeta_ **P3**.

> [!WARNING]  
> Si es la **primera** vez **arrancando** el proyecto es **necesario instalar** todas las [**dependencias**](#dependencias). Una forma de instalar estas **dependencias** es como se menciona en el siguiente apartado: [Arrancar el proyecto mediante `npm`](#2-desde-la-línea-de-comandos-usando-npm)

2. Ejecuta el siguiente comando:

   ```
   node server.js
   ```

Si todo va bien, verás en la **terminal** un mensaje indicando que el **servidor** está _corriendo_ en el **_puerto_** `8082`.

![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P3/wiki/terminal_node.png?raw=true)

#### 2. Desde la línea de comandos (usando `npm`)
1. Asegúrate de estar dentro de la _carpeta_ **P3**.

2. Ejecutar:

   2.1. Si es la **primera vez corriendo el proyecto** es necesario **instalar** las [**dependencias**](#dependencias) mediante:
   ```
   npm install
   ```

   2.2. Con las **dependencias instaladas**, tras haberlas instalado ejecutando el paso anterior o si mediante otro método, para correr el proyecto hay 
   que usar el siguiente **comando**:
   ```
   npm start
   ```

   Esto **ejecutará automáticamente** `server.js` gracias al _script_ definido en el archivo `package.json`.

   ![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P3/wiki/terminal_npm.png?raw=true)

#### 3. Desde Visual Studio Code
1. Abre **_Visual Studio Code_** y accede a la _carpeta_ **public** dentro de la carpeta **P3**.

2. Abre el archivo `server.js`.

3. Haz clic en el **botón** `Run and Debug`.
 
   ![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P3/wiki/boton_run_vsc.png?raw=true)
   
   Esto abrirá la terminal integrada de **VS Code** y **lanzará el servidor**.

   ![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P3/wiki/ejecucion_vsc.png?raw=true)

### Acceso al Chat
Una vez lanzado el **servidor** (por cualquiera de las **tres** [_formas_](#cómo-hacer-funcionar-el-proyecto)), puedes acceder a la página principal de _**GalactiChat**_ de las siguientes maneras:

1. **Pinchando** directamente sobre la _**URL**_ que aparece en la terminal.

2. **Escribiendo** manualmente la **dirección** en tu _navegador_: `http://localhost:8082/`

Esto abrirá la **página de inicio** de _**GalactiChat**_.

![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P3/wiki/pag_principal.png?raw=true)

### Uso del chat
En resumen, con esta aplicación se puede hacer:

#### Inicio de sesión
- Al abrir la **página principal**, se te pedirá que introduzcas un **nombre de usuario**. Este nombre se usará para **identificarte** en los dieferentes **chats**.

#### Chat general
- Una vez introducido el nombre de usuario, accederás automáticamente al **chat general**, donde podrás **enviar mensajes** de texto visibles para todos los **usuarios conectados**.

#### Chats individuales
- También tendrás acceso a **chats privados** con cada uno de los **usuarios conectados** en ese momento.

#### Mensajería en tiempo real
- Todos los **mensajes** se envían y reciben en **tiempo real** gracias a la tecnología **`WebSocket`** (_`Socket.IO`_).

### Cierre del servidor
- Para **detener el servidor**, sigue estas instrucciones **según el método** que hayas **utilizado**:

- **Terminal**: presiona `Ctrl + C`.

- **Visual Studio Code**: haz clic sobre el **botón de stop** (■) en la terminal integrada.

   ![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P3/wiki/cierre_conexion_vsc.png?raw=true)

---
## Documentación Técnica

### Estructura del proyecto
La **estructura del proyecto** está organizada dentro de la _carpeta_ _**P3/public**_. A continuación, se detalla la disposición de archivos y carpetas:

```
P3/
└── public/
    ├── server.js               # Servidor principal en Node.js
    ├── index.html              # Página del chat (interfaz)
    ├── package.json            # Dependencias del proyecto
    ├── css/                    # Archivos de estilo CSS
    ├── img/                    # Imágenes utilizadas en la interfaz
    ├── js/                     # Scripts del JavaScript (incluye client.js)
    ├── json/                   # Archivos de datos en formato JSON (base de datos)
    └── audio/                  # Archivos de audio utilizados por la aplicación
```

El proyecto está **estructurado** en varias _carpetas_ y _archivos_ para mantener una organización clara y facilitar el desarrollo y mantenimiento. Esta organización permite separar de manera eficiente la lógica del **cliente** y **servidor**, los archivos de **estilo**, los _scripts_ adicionales, los **recursos multimedia** y la **base de datos**.

#### 🖥️ Raíz del proyecto (`P3/public`)
Contiene el archivo `server.js`, que actúa como **servidor web** en `Node.js`. Este servidor gestiona las conexiones _**WebSocket**_, sirve los _archivos estáticos_ y maneja la _lógica principal_ del chat en tiempo real. También contiene, la página del chat (`chat.html`) y el fichero `package.json` que contiene **información del proyecto** y las **dependencias** de este. Además, contiene todos los archivos que el servidor debe servir a los clientes, organizados en varias subcarpetas según su tipo.

##### 🎨 CSS (`public/css/`)
Contiene las **hojas de estilo** que definen la _apariencia visual_ de las diferentes páginas:

- `styles_main.css`: **Estilos** para la **página de bienvenida**.
- `styles_chat.css`: **Estilos** específicos para la **interfaz del chat**.

##### 🖼️ Imágenes (`public/img/`)
Carpeta destinada a almacenar los **recursos gráficos** utilizados en el proyecto:

- `favicon.ico`: _Ícono_ del sitio web.
- `chat.png`: _Logo_ del chat utilizado en la interfaz.

##### 📝 JavaScript (`public/js/`)
Contiene los scripts **_JavaScript_** que proporcionan funcionalidades:

- `client.js`: Archivo que gestiona la **lógica del cliente**, como el _envío_ y _recepción_ de **mensajes**, la **gestión de salas**, y la **interacción** con el _servidor_ mediante _**WebSocket**_.

📦 Base de datos (public/json/)
Contiene **ficheros _JSON_**:

- _users.json_: Archivo que **guarda los nombres** de usuario registrados para **evitar duplicados**.

##### 🔊 Audios (`public/sounds/`)
Carpeta destinada a almacenar los **recursos de audio** utilizados en el proyecto:

- `new_message.mp3`: Notificación al **recibir un mensaje**.
- `send_message.mp3`: Sonido de **envío de mensaje**.

---
### Tecnologías utilizadas
El proyecto **_GalactiChat_** utiliza un conjunto de tecnologías tanto en el **backend** como en el **frontend** para proporcionar un sistema de mensajería en tiempo real.

#### Backend
El **backend** se desarrolla en `Node.js` y emplea las siguientes **librerías**:

- **express**: Para gestionar las _rutas HTTP_ y servir _archivos estáticos_.

- **http**: Para crear el servidor web.

- **socket.io**: Para la _comunicación_ bidireccional en tiempo real entre _cliente_ y _servidor_.

- **path**: Para manipular _rutas_ del sistema de archivos.

- **colors**: Para mejorar la _legibilidad_ de los mensajes en consola.

- **fs**: Para gestionar _archivos_, como _lectura_ y _escritura_ de datos.

#### Frontend
El **frontend** está construido con:

- **HTML**: _Estructura_ de la interfaz.

- **CSS**: _Estilización_ de la página.

- **JavaScript**: _Lógica del cliente_, incluyendo el manejo de eventos de _Socket.io_.

---
### Página Principal
La **página principal** de _**GalactiChat**_ sirve como **punto de entrada** para los usuarios. Su propósito es permitir que los usuarios ingresen un **nombre de usuario** único antes de acceder al chat. A continuación, se detalla su estructura, funcionalidad y diseño.

#### Propósito de la Página Principal

![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P3/wiki/pag_principal.png?raw=true)

La **página principal** tiene las siguientes **funciones**:

- **Validación** del nombre de **usuario**: _Verifica_ que el _nombre_ de usuario ingresado _no esté en uso_.
- **Registro** del usuario.
- **Redirección** al chat: Una vez _validado_ y _registrado_, redirige al usuario a la [**página del chat**](#interfaz-del-chat) con su nombre de usuario.

---
### Interfaz del Chat

![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P3/wiki/pag_chat.png?raw=true)

La **interfaz del chat** está diseñada para ser _intuitiva_, _funcional_ y visualmente _atractiva_, permitiendo a los usuarios interactuar en _tiempo real_ con otros participantes. La interfaz del chat está dividida en tres secciones principales:

- **Menú Superior**: Contiene el _logo_ del chat, el nombre del _usuario_ conectado y un botón para _cerrar sesión_.
- **Barra Lateral**: _Lista_ de _usuarios_, que a su vez son las salas de `chat privados` _disponibles_, incluyendo el _chat general_ y las _salas privadas_.
- **Área Principal del Chat**: Zona donde se muestran los `mensajes` y se permite la _entrada de texto_.

El archivo `chat.html` define la **estructura** principal de la **interfaz**. Mientras, el archivo `styles_chat.css` define el **estilo**, que en general se intenta seguir un tema _galáctico_.

A continuación, se muestra un resumen de los elementos clave:

#### Menú Superior

El **menú superior** proporciona información básica y opciones rápidas para el usuario. Incluye:

- **Logo** del chat: Representa la _identidad visual_ del proyecto.
- Nombre del **usuario**: Muestra el **nombre** del _usuario conectado_.
- Botón de **cierre de sesión**: Permite al usuario _salir_ del chat. El **botón** de cierre de sesión emite un **evento** al servidor para **desconectar** al usuario y **redirige** a la **página principal**.

#### Barra Lateral
La **barra lateral** muestra una **lista** de **usuarios conectados**, que a su vez son las **salas de chats privados** disponibles. Incluye:

- **Chat General**: Sala predeterminada para el uso de **todos los usuarios**.
- **Chats Privados**: Generadas dinámicamente por usuario conectado. Sirven para intercambiar **mensajes con solo un usuario** conectado en concreto.

#### Área Principal del Chat
Muestra los **mensajes** enviados y recibidos en la **sala activa** (_general_ o _privada_).

- Los mensajes se añaden dinámicamente al _DOM_ mediante la _función_ `añadirMensaje`.

#### Zona de Entrada
Permite al usuario **escribir** y **enviar** mensajes.

- Al presionar `Enter` o el **botón** `Enviar`, el mensaje se envía al servidor.

#### Indicador de Escritura
Muestra un **mensaje** cuando otros **usuarios están escribiendo** en la sala activa.

#### Notificaciones de Mensajes
Se **reproducen sonidos** para notificar al usuario sobre **mensajes enviados** y **recibidos**.

- Los **sonidos** se cargan al inicio y se **reproducen** según el tipo de mensaje: un tipo para cuando se **envía un mensaje** y otro tipo cuando se **recibe un mensaje**.

---
###  Flujo de uso
El **flujo** de uso completo de la aplicación _**GalactiChat**_, desde que el **usuario accede** a la página principal hasta el **final de la conexión**.

```mermaid
graph TD
 A[Inicio] --> B[Acceso a la página principal]
    B --> C{¿Nombre de usuario ingresado?}
    C -->|No| D[Mostrar mensaje de error]
    C -->|Sí| E[Enviar solicitud POST a /check-username]
    E --> F{¿Nombre de usuario disponible?}
    F -->|No| G[Mostrar mensaje de error]
    F -->|Sí| H[Registrar usuario en /register-username]
    H --> I[Redirigir a chat.html]

    I --> J[Conexión WebSocket con el servidor]
    J --> K[Unir al usuario a la sala general]
    K --> L[Mostrar mensaje de bienvenida]
    K --> M[Actualizar lista de usuarios conectados]

    M --> N{¿Acción del usuario?}
    N -->|Enviar mensaje| O[Emitir evento 'message' al servidor]
    N -->|Escribir mensaje| P[Emitir evento 'typing' al servidor]
    N -->|Cambiar de sala| Q[Emitir evento 'startPrivateChat']
    N -->|Cerrar sesión| R[Emitir evento 'logout' al servidor]

    O --> S[Reenviar mensaje a la sala correspondiente]
    P --> T[Notificar a los usuarios de la sala activa]
    Q --> U[Crear sala privada y notificar a los usuarios]
    R --> V[Eliminar usuario de las listas conectadas]
    V --> W[Actualizar lista de usuarios conectados]
```

#### 1. Acceso a la Página Principal
- **Acción del Usuario**:
El usuario accede a la _URL_ principal del servidor `http://localhost:8082/`.

- **Comportamiento del Cliente**:
El servidor responde con la [_página principal_ (/)](#página-principal), que incluye:
   - Un **formulario** para ingresar el nombre de usuario.
   - Un botón para enviar el formulario.

- **Validación del Nombre de Usuario**:
   1. El usuario **ingresa un nombre de usuario** en el campo de texto.
   2. Al presionar el botón `Entrar`, se ejecuta el siguiente flujo:
      - Se envía una solicitud **POST** al _endpoint_ `/check-username` para **verificar** si el nombre de **usuario** ya está registrado.
      - Si el nombre está **disponible**:
         - Se envía una solicitud **POST** al _endpoint_ `/register-username` para **registrar** el nombre de **usuario**.
         - El servidor guarda el nombre en el archivo `users.json`.
         - El cliente es **redirigido** a `chat.html` con el **nombre de usuario** como **parámetro** de consulta (`?username=nombre`).
      - Si el nombre **no** está **disponible**:
         - Se muestra un **mensaje de error** al usuario.

- **Comportamiento del Servidor**:
   - **Endpoint** `/check-username`:
      - _Verifica_ si el _nombre_ de usuario ya existe en `users.json`.
      - Responde con `{ success: true }` si está disponible o `{ success: false, message: 'El nombre de usuario ya está en uso.' }` si no lo está.
   - **Endpoint** `/register-username`:
      - _Registra_ el _nombre_ de usuario en `users.json`.
      - Responde con `{ success: true, redirectUrl: '/chat.html?username=nombre' }`.

#### 2. **Conexión al Chat**:
- **Acción del Usuario**:
El usuario es **redirigido** a `chat.html` con su nombre de usuario como **parámetro** de consulta (`?username=nombre`).

- **Comportamiento del Cliente**:
   1. _Validación del Nombre de Usuario_:
      - El script en `chat.html` verifica si el **parámetro** `username` está presente en la _**URL**_.
      - Si **no** está **presente**, muestra un **mensaje de error** y redirige al usuario a la página principal.
   2. _Inicialización del Cliente_:
      - Se establece una **conexión _WebSocket_** con el _servidor_, enviando el _nombre de usuario_ como **parámetro** de consulta.
      - Se **inicializan** los **elementos** de la **interfaz**, como la _lista de chats_, el _área de mensajes_ y el _indicador de escritura_.

- **Comportamiento del Servidor**:
   - Conexión _WebSocket_:
      - El **servidor** recibe el **nombre de usuario** del cliente y lo **asocia** con su `socket.id`.
      - El usuario es **añadido** a la **sala general**.
      - Se envía un **mensaje de bienvenida** al usuario.
      - Se **notifica** a los demás **usuarios** de la **nueva conexión**.
      - Se **actualiza** la **lista de usuarios** conectados.

#### 3. **Envío de Mensajes**:
- **Acción del Usuario**:
El usuario **escribe** un **mensaje** en el campo de entrada y lo envía presionando `Enter` o haciendo clic en el _botón_ `Enviar`.

- **Comportamiento del Cliente**:
   1. Evento `keypress` o `click`:
      - El **cliente** emite un _evento_ `message` al servidor con el contenido del **mensaje** y la **sala activa**.
      - Si el **usuario** estaba **escribiendo**, también emite un _evento_ `typing` con `isTyping: false`.

- **Comportamiento del Servidor**:
   - Evento `message`:
      - **Maneja** los **mensajes enviados** por los usuarios.
      - Si el mensaje comienza con `/`, se interpreta como un **comando**.
      - Si no, **reenvía el mensaje** a todos los usuarios en la **sala correspondiente**.

#### 4. **Indicador de Escritura**:
- **Acción del Usuario**:
Un **usuario** comienza a **escribir** en el campo de entrada.

- **Comportamiento del Cliente**:
   1. Evento `input`:
      - El cliente emite un **evento** `typing` al servidor con `isTyping: true`.
      - Si el usuario **elimina** o **envía** el mensaje, emite `isTyping: false`.

- **Comportamiento del Servidor**:
   - Evento `typing`:
      - El servidor **reenvía el evento** a todos los **usuarios** en la **sala activa**, indicando **_quién_ está escribiendo**.

#### 5. **Cambio de Sala**:
- **Acción del Usuario**:
El usuario hace **clic** en una **sala** de la [**barra lateral**](#barra-lateral).

- **Comportamiento del Cliente**:
   1. Evento `click`:
      - El cliente **cambia** la **sala activa** y actualiza la interfaz:
         - **Limpia** el [_área de mensajes_](#área-principal-del-chat).
         - **Muestra** los **mensajes** de la **nueva sala** desde el historial.
         - **Reinicia** el **contador de mensajes no leídos** para la sala.
      - Emite un **evento** al servidor si la sala seleccionada es privada.

- **Comportamiento del Servidor**:
   - Evento `startPrivateChat`:
      - El servidor **crea** una **sala privada** entre los **dos usuarios**.
      - **Notifica** al **usuario** que se ha entrado en la **sala privada**.

#### 6. **Desconexión**:
- **Acción del Usuario**:
El usuario **cierra la pestaña** o hace clic en el **botón** `Cerrar sesión`.

- **Comportamiento del Cliente**:
   1. Cierre de Sesión:
      - El cliente emite un **evento** `logout` al servidor.
      - **Redirige** al usuario a la [**página principal**](#página-principal).

- **Comportamiento del Servidor**:
   - Evento `disconnect`:
      - El servidor **elimina al usuario** de las **listas** de usuarios conectados.
      - **Libera** el **nombre** de usuario en `users.json`.
      - **Notifica** a los **demás usuarios** de la **desconexión**.
      - **Actualiza** la **lista de _usuarios conectados_**.

#### 7. Resumen del Flujo
   1. **Inicio**:
      - El usuario accede a la [**página principal**](#página-principal), ingresa un **nombre de usuario** y es **redirigido** al [**chat**](#interfaz-del-chat).
   2. **Interacción**:
      - El usuario **envía/recibe** mensajes, **cambia de sala**, y ve quién está **escribiendo** y **conectado**.
   3. **Desconexión**:
      - El usuario **cierra sesión** o se **desconecta**, y el servidor actualiza el estado global.

---
### Funcionamiento del Servidor
El **servidor** de _**GalactiChat**_ está diseñado para **gestionar** las **conexiones** de los usuarios, **manejar** la **lógica** del chat en tiempo real y **servir** los **archivos estáticos** necesarios para la interfaz del cliente. El servidor está definido en el archivo [`server.js`](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P3/public/server.js).

#### Configuración del Servidor

##### Dependencias
El servidor utiliza las siguientes **dependencias**:

- `Express`: Para manejar **rutas HTTP** y servir **archivos estáticos**.
- `Socket.IO`: Para gestionar la **comunicación** en tiempo real mediante **WebSockets**.
- `HTTP`: Para crear el **servidor HTTP** base.
- `FS`: Para manejar el **sistema de archivos** (**lectura** y **escritura** de datos).
- `Path`: Para manejar **rutas de archivos**.
- `Colors`: Para mejorar la **visualización de logs** en la consola.

##### Configuración Inicial
- **Puerto**: El servidor escucha en el **puerto** `8082`.
- **Archivo de Usuarios**: Los **usuarios registrados** se **almacenan** en un archivo _JSON_ `users.json`. Si no existe, se **crea automáticamente**.

#### Rutas _HTTP_
El servidor utiliza `Express` para manejar las siguientes **rutas**:

- **Página Principal** (`GET /`)
   - Sirve la **página principal** de bienvenida, que incluye un **formulario** para ingresar el **nombre** de usuario.

- **Verificar Nombre de Usuario** (`POST /check-username`)
   - Comprueba si el **nombre de usuario** ingresado ya está **registrado**.
   - Responde con `{ success: true }` si está **disponible** o `{ success: false, message: 'El nombre de usuario ya está en uso.' }` si **no** lo está.

- **Registrar Nombre de Usuario** (`POST /register-username`)
   - **Registra** el **nombre** de usuario en el archivo `users.json`.
   - **Responde** con `{ success: true, redirectUrl: '/chat.html?username=nombre' }`.

#### Gestión de _WebSocket_
El **servidor** utiliza `Socket.IO` para **manejar la comunicación** en tiempo real. Los eventos principales son:

###### Conexión (`connect`)
- Se ejecuta cuando un **cliente se conecta al servidor**.
- **Asocia** el **nombre** de usuario con el `socket.id`.
- **Une** al usuario a la **sala general**.
- Envía un **mensaje de bienvenida** al usuario y **notifica** a los **demás usuarios** de la **nueva conexión**.

###### Desconexión (`disconnect`)
- Se ejecuta cuando un **cliente** se **desconecta**.
- **Elimina** al **usuario** de las **listas** de usuarios **conectados**.
- **Notifica** a los demás **usuarios** y **actualiza** la **lista** de usuarios conectados.
- **Libera** el **nombre** de usuario en `users.json`.

###### Enviar Mensajes (`message`)
- El servidor **recibe el mensaje** y lo **reenvía** a todos los **usuarios** en la **sala correspondiente**.
- Si el **mensaje** comienza con `/`, se interpreta como un **comando** y se procesa en consecuencia:
   - `/help`: Lista de **comandos disponibles**.
   - `/list`: **Número** de **usuarios conectados**.
   - `/hello`: **Saludo** del **servidor**.
   - `/date`: **Fecha** y **hora** actual.
   - **Otros** comandos no reconocidos generan un **mensaje de error**.

###### Indicador de Escritura (`typing`)
- **Notifica** a los **usuarios** de una **sala** cuando alguien **está escribiendo**.

###### Chats Privados (`startPrivateChat`)
- Crea una **sala privada** entre dos usuarios.
- Se notifica que se ha **creado la sala**.

#### Persistencia de Datos
El **servidor** utiliza un archivo _JSON_ (`users.json`) para **almacenar** los nombres de **usuario registrados**. Este archivo se **actualiza** cada vez que un **usuario **se **registra** o se **desconecta**.

---
### Funcionamiento del Cliente
El **cliente** de _**GalactiChat**_ es responsable de la **interacción** del usuario con el **chat**, incluyendo la **conexión al servidor**, la **gestión** de **mensajes**, la interacción en tiempo real mediante _WebSocket_ y la **actualización** dinámica de la **interfaz**. 

#### Conexión al Servidor
##### Inicialización
El **cliente** _establece_ una **conexión** con el **servidor** mediante `Socket.IO` al cargar la página del chat. El **nombre** de usuario se pasa como **parámetro** de consulta en la conexión.

##### Validación del Nombre de Usuario
Antes de establecer la conexión, el cliente **verifica** que el **nombre** de usuario **esté** presente en la `URL`. Si **no** lo está, **redirige** al usuario a la _página principal_.

#### Gestión de Mensajes
##### Envío de Mensajes
El cliente permite **enviar mensajes** al servidor **mediante dos _acciones_**:
1. Presionando la **tecla** `Enter` en el campo de entrada.
2. Haciendo clic en el **botón** `Enviar`.

##### Recepción de Mensajes
El cliente escucha el **evento** `message` emitido por el servidor y **actualiza** la _interfaz_ con el mensaje recibido.

#### Eventos de _WebSocket_
El **cliente** _interactúa_ con el **servidor** mediante varios **eventos** de _WebSocket_:

- **Eventos Emitidos**
   - `message`: **Envía** un **mensaje** al **servidor**.
   - `typing`: **Notifica** al **servidor** cuando el **usuario** está **escribiendo** o ha dejado de escribir.
   - `startPrivateChat`: **Solicita** al servidor **iniciar un chat privado** con otro usuario.
   - `logout`: **Notifica** al servidor que el _usuario_ ha **cerrado sesión**.

- **Eventos Escuchados**
   - `message`: **Recibe mensajes** de otros usuarios en la **sala activa**.
   - `serverMessage`: **Recibe mensajes del servidor** (notificaciones, comandos, etc.).
   - `userTyping`: **Actualiza** el _indicador_ de **escritura** cuando otros usuarios están escribiendo.
   - `privateRoomCreated`: **Notifica** al _cliente_ que se ha creado una **sala privada**.
   - `updateUserList`: **Actualiza** la _lista_ de **usuarios conectados**.
   - `errorMessage`: **Maneja errores** enviados por el servidor.

#### Interactividad
##### Cambio de Sala
El **cliente** permite **cambiar de sala** al hacer _clic_ en un **chat** de la **barra lateral**. Esto _actualiza_ la **sala activa**, _muestra_ los **mensajes** de la **nueva sala** y _reinicia_ el **contador de mensajes no leídos**.

##### Indicador de Escritura
El **cliente** muestra un **indicador** cuando _otros usuarios_ están **escribiendo** en la **sala activa**.

##### Cierre de Sesión
El **cliente** permite al usuario **cerrar sesión** mediante un **botón**, _notificando_ al **servidor** y **redirigiendo** a la _página principal_.

---
## Mejoras
### 📂 _**Organización**_ del proyecto en carpetas  
Se ha [**estructurado**](#estructura-del-proyecto) el proyecto en distintas **carpetas** para mejorar la organización y facilitar la gestión de archivos. 

### 📱 Implementación para otros dispositivos (_responsive_)
Se ha adaptado la **página del chat** para que sea completamente _**responsive**_ y se vea bien en distintos tamaños de pantalla, desde ordenadores hasta móviles.

### 🔊 Sonidos de notificación
Se han añadido **sonidos** para mejorar la experiencia del usuario:

- Sonido de **mensaje recibido**: Se reproduce un sonido cuando el usuario recibe un mensaje de otro participante.
- Sonido de **mensaje enviado**: Se reproduce un sonido al enviar un mensaje, confirmando la acción.

### 🧑‍💻 _Nicknames_ para los usuarios
Ahora los usuarios pueden ingresar un _nickname_ único al acceder al chat. Este nombre se utiliza para **identificarlos** en las _salas_ y en los _mensajes_ enviados.

- Se **valida** que el _nickname_ no esté en uso antes de permitir el acceso.
- Los _nicknames_ se muestran en la **lista** de **usuarios conectados** y en los **mensajes**.

### ✍️ Indicador de escritura
Se ha implementado la funcionalidad de "_El usuario X está escribiendo..._", que permite a los usuarios saber cuándo alguien está escribiendo un mensaje en la sala activa.

- El _indicador_ se **actualiza** en **tiempo real** y desaparece cuando el usuario _elimina_ o _manda_ el mensaje.

### 👥 Lista de usuarios conectados
Se muestra una **lista** dinámica de los **usuarios conectados** en la _barra lateral_.

- Los usuarios pueden ver quién está **conectado**.
- La **lista** se _actualiza_ automáticamente cuando un _usuario_ se **conecta** o **desconecta**.

### 📩 Mensajes directos entre usuarios
Se ha añadido la funcionalidad de **mensajes privados**:

- Los usuarios pueden iniciar un **chat privado** con cualquier participante de la _**lista** de usuarios conectados_.
- Se crea una **sala privada** única para cada conversación, asegurando la privacidad de los mensajes.

### 🔢 Contador de mensajes no leídos
Se ha incorporado un **contador de mensajes no leídos** para cada sala:

- Si el usuario **recibe** _mensajes_ en una _sala_ que **no** está **activa**, se muestra un **contador** junto al **nombre de la sala**.
- El **contador** se _reinicia_ automáticamente al _entrar_ en la **sala correspondiente**.

---
## Licencia
[![](https://raw.githubusercontent.com/dsanta2021/LTAW-Practicas/c350bc1d51084cee6a1cf4d64beeffb8600e0e4b/P0/P0-2/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en)