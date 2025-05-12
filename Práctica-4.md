# Práctica 4: Chat:Home

![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P4/wiki/LTAW_p4.jpg?raw=true)

# Índice
* [Especificaciones](https://github.com/myTeachingURJC/2024-2025-LTAW/wiki/L11:-Practica-4_1)

* [Manual de Usuario](#Manual-de-Usuario)
  * [Requisitos](#Requisitos)
  * [Dependencias](#dependencias)
  * [¿Cómo hacer funcionar el proyecto?](#cómo-hacer-funcionar-el-proyecto)
  * [Cierre del servidor](#cierre-del-servidor)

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

   1. **Descargando** la carpeta [_`public`_](https://github.com/dsanta2021/LTAW-Practicas/tree/main/P4/public) dentro de la carpeta **`P4`**, que 
   contiene todos los archivos necesarios.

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
> Si es la **primera** vez **arrancando** el proyecto es **necesario instalar** todas las **dependencias**. Una forma de instalar estas **dependencias** es mediante el comando `npm install`, desde la carpeta del proyecto.

### ¿Cómo hacer funcionar el proyecto?