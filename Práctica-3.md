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
> Si es la **primera** vez **arrancando** el proyecto es **necesario instalar** todas las **dependencias**. Una forma de instalar estas **dependencias** 
es como se menciona en el siguiente apartado: [Arrancar el proyecto mediante `npm`](#2-desde-la-línea-de-comandos-usando-npm)

2. Ejecuta el siguiente comando:

   ```
   node server.js
   ```

Si todo va bien, verás en la **terminal** un mensaje indicando que el **servidor** está _corriendo_ en el **_puerto_** `8082`.

![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P3/wiki/terminal_node.png?raw=true)

#### 2. Desde la línea de comandos (usando `npm`)
1. Asegúrate de estar dentro de la _carpeta_ **P3**.

2. Ejecutar:

   2.1. Si es la **primera vez corriendo el proyecto** es necesario **instalar** las **dependencias** mediante:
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
## Mejoras

---
## Licencia
[![](https://raw.githubusercontent.com/dsanta2021/LTAW-Practicas/c350bc1d51084cee6a1cf4d64beeffb8600e0e4b/P0/P0-2/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en)