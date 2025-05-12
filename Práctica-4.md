# Práctica 4: Chat:Home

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

   2. Una vez haya acabado el proceso anterior, se habrá creado un **ficheros ejecutable** para las tu _sistema operativo_ (solo válido para _Linux_ y _Windows_). 

      ![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P4/wiki/app_local_linux.png?raw=true)

   3. Por último, solo es necesario **abrir** este archivo haciendo _click_ en él. 

   > [!Important]  
   > Este paso solo es necesario hacerlo **una vez**. Una vez se haya creado el **archivo ejecutable**, se puede **abrir** la _interfaz_ del _servidor_ haciendo _click_ en este _ficheros ejecutable_.


Da igual la forma de poner en marcha el proyecto, el resultado es el mismo: ver la **interfaz gráfica** del **servidor** de _**GalactiChat**_ de forma **nativa**.

![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P4/wiki/interfaz_principal.png?raw=true)


### Uso de la interfaz
La **interfaz gráfica** del **servidor** de _**GalactiChat**_ permite al _administrador_ o _usuario_ **ver** y **controlar** el estado del servidor de chat de forma visual y sencilla. Desde esta interfaz se puede:

- **Consultar** las versiones de _Node.js_, _Electron_ y _Chrome_ utilizadas por la aplicación.
- Ver el **número de usuarios conectados** en tiempo real.
- Visualizar la **dirección IP local** y el **código QR** para que otros dispositivos puedan **conectarse** fácilmente al chat desde la red local.
- **Enviar** _mensajes de prueba_ al chat.
- **Ver** los **mensajes** de los diferentes **chats**.
- Mostrar **información** detallada del **sistema** (memoria, directorios, usuario, etc.) en una ventana emergente.


---
## Licencia
[![](https://raw.githubusercontent.com/dsanta2021/LTAW-Practicas/c350bc1d51084cee6a1cf4d64beeffb8600e0e4b/P0/P0-2/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en)