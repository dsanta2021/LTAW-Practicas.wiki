# Práctica 2: Interacción cliente-servidor

![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P2/wiki/LTAW_p2.jpg?raw=true)

# Índice
* [Especificaciones](https://github.com/myTeachingURJC/2024-2025-LTAW/wiki/L5:-Practica-2_1#práctica-2-especificaciones)

* [Manual de Usuario](#Manual-de-Usuario)
  * [Requerimientos](#Requerimientos)
  * [Arranque/ejecución del proyecto](#c%C3%B3mo-hacer-funcionar-el-proyecto)
  * [Cierre del servidor](#Cierre-del-servidor)

* [Documentación Técnica](#Documentación-Técnica)
  * [Organización del Proyecto](#organización-del-proyecto)

  * [Base de Datos](#)

  * [Servidor Web](#servidor-web)
      * [Módulos](#importación-de-módulos)
      * [Tipos MIME](#mapeo-de-tipos-mime)
      * [Servidor HTTP](#creación-del-servidor)
      * [Cookies](#cookies)
      * [Funciones](#funciones)
      * [Búsqueda con autocompletado](#funciones-externas-scriptjs)
      * [Inicio del servidor](#iniciar-el-servidor)

  * [Front-end](#front-end)
      * [Páginas de Usuario](#páginas-de-usuario)
      * [Páginas de Administrador](#páginas-de-administrador)

* [Mejoras](#mejoras)
* [Licencia](#Licencia)

---
## Manual de Usuario
### Requerimientos

1. Es necesario tener instalado [**node.js**](https://nodejs.org/es/download) y cualquier API, por ejemplo [**Visual Studio Code**](https://code.visualstudio.com/download).
2. En este proyecto se ha trabajado con la versión v22.14.0. Para ver la versión de **node.js** se ejecuta en la terminal el siguiente comando: ```node -v```
3. Una vez instaladas estas dos herramientas, es necesario tener acceso a los ficheros del proyecto. Se pueden obtener de dos formas:
   1. Descargando la carpeta [_Public_](https://github.com/dsanta2021/LTAW-Practicas/tree/main/P2/public) dentro de la carpeta **P2** y, además, el fichero [**tienda.js**](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P2/tienda.js).
   2. Clonando este [repositorio](https://github.com/dsanta2021/LTAW-Practicas). Dentro de él se usarían los ficheros dentro de la carpeta **P2** como son **tienda.js** y todos los que hay en la carpeta _Public_.

### ¿Cómo hacer funcionar el proyecto?
Hay dos formas de _ejecutar_ el **servidor web** para poder acceder a la tienda online:

1. Desde la línea de comandos:
   1. **Abre una terminal** y accede hasta la **carpeta P2**.
   2. Ejecuta la siguiente instrucción:
      ```
      node tienda.js
      ```
      Al ejecutarlo debería de salir lo siguiente:

         ![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P2/wiki/ejecucion_terminal.png?raw=true)

   3. Ahora, de nuevo, hay dos opciones:
      1. **Pinchar sobre la _URL_** que ha aparecido en la terminal.
      2. **Abre el navegador** de tu preferencia y **escribe** lo siguiente: ```https://localhost:8001/```

   Con estos tres simples pasos, se debería de ver desde el navegador la **página principal de la FrikiShop**:

      ![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P2/wiki/pagina_principal_tienda.png?raw=true)

2. Desde **Visual Studio Code**:
   1. **Abre Visual Studio Code** y accede a la **carpeta P2**.
   2. Abre el fichero **tienda.js** y **ejecútalo** como se ve en la siguiente imagen (botón resaltado en _verde_):
      ![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P2/wiki/boton_ejecucion_vs.png?raw=true)

      Al darle al botón **_Run and Debug_** se abrirá la terminal de Visual Studio Code:
         ![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P2/wiki/enlace_vs.png?raw=true)

      Como en la opción anterior, hay dos opciones:
         1. **Pinchar sobre la _URL_** que ha aparecido en la terminal.
         2. **Abre el navegador** de tu preferencia y **escribe** lo siguiente: ```https://localhost:8001/```

      Con estos pasos, se debería de ver desde el navegador la **página principal de la FrikiShop**:

      ![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P1/wiki/pagina_principal_tienda.png?raw=true)

### Cierre del servidor
Para cerrar el servidor, según si se ha abierto en el **terminal** o en **Visual Studio Code**, se debe hacer de la siguiente forma:
* **Terminal**: presionar ```Ctrl + C```

* **Visual Studio Code**: pinchar sobre el icono de **stop**:

   ![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P1/wiki/cierre_desde_vsc.png?raw=true)

---
## Documentación Técnica

En esta práctica se ha desarrollado una **tienda online** friki (**FrikiShop**) funcional utilizando **tecnologías web**. El proyecto incluye tanto el desarrollo del **servidor**, basado en **Node.js**, como la creación del **frontend**, formado por páginas _HTML_ "_creadas al vuelo_", hojas de estilo _CSS_ y _JavaScript_. Además, la tienda permite la **navegación** entre productos, la gestión del **carrito de compra**, el proceso de **registro e inicio de sesión** de usuarios y funcionalidades de **administración**, como la gestión de pedidos y productos. La **información** de los _productos_ está almacenada en una** base de datos** en formato **JSON**.

### Organización del Proyecto
```
P2/                                          # Carpeta principal del proyecto
├── tienda.js                                # Servidor web en Node.js
├── public/                                  # Archivos estáticos
│   ├── css/                                 # Hojas de estilo CSS
│   │   │── styless.css                      # CSS de la página principal de la tienda
│   │   │── styless_products.css             # CSS de las páginas de los productos
│   │   │── styles_error.css                 # CSS de las páginas de error
│   │   │── styles_login_register.css        # CSS de las páginas de Log-In y Registro
│   │   │── styles_carrito.css               # CSS de la página del carrito
│   │   │── styles_finalizar_pedido.css      # CSS de la página de compra
│   │   │── styless_pedido_confirmado.css    # CSS de la página de compra finalizada con éxito
│   │   │── styles_root.css                  # CSS de la página principal del Administrador
│   │   │── styles_lista_pedidos.css         # CSS de la página del Administrador para ver los pedidos
│   │   │── styles_new_product.css           # CSS de la página del Administrador para añadir un producto
│   │   │── styles_modificar_productos.css   # CSS de la página del Administrador para ver los productos y puede acceder a su modificación
│   │   └── styles_editar_producto.css       # CSS de la página del Administrador para modificar un producto
│   ├── img/                                 # Imágenes de la tienda
│   ├── js/                                  # Scripts JavaScript 
│   │   └── script.js                        # Funciones específicas de las páginas
│   └── json/                                # Ficheros JSON
│       └── tienda.json                      # Base de datos de la tienda
```
```mermaid
graph TD;
    P2["📂 P2 (Proyecto de Tienda Online)"]
    P2 -->|📄| tienda.js["tienda.js (Servidor Node.js)"]

    subgraph Public["📂 public (Archivos estáticos)"]
        subgraph CSS["📂 css (Hojas de estilo)"]
            styles_main["📄 styless.css (Página principal)"]
            styles_products["📄 styless_products.css (Productos)"]
            styles_error["📄 styles_error.css (Errores)"]
            styles_login_register["📄 styles_login_register.css (Login y Registro)"]
            styles_carrito["📄 styles_carrito.css (Carrito)"]
            styles_finalizar["📄 styles_finalizar_pedido.css (Finalizar compra)"]
            styles_pedido_confirmado["📄 styless_pedido_confirmado.css (Compra confirmada)"]
            styles_root["📄 styles_root.css (Inicio Administrador)"]
            styles_lista_pedidos["📄 styles_lista_pedidos.css (Ver pedidos)"]
            styles_new_product["📄 styles_new_product.css (Añadir producto)"]
            styles_modificar_productos["📄 styles_modificar_productos.css (Lista de productos)"]
            styles_editar_producto["📄 styles_editar_producto.css (Editar producto)"]
        end
        
        subgraph IMG["📂 img (Imágenes)"]
        end
        
        subgraph JS["📂 js (Scripts JavaScript)"]
            script["📄 script.js (Funciones de las páginas)"]
        end
        
        subgraph JSON["📂 json (Ficheros JSON)"]
            tienda_json["📄 tienda.json (Base de datos)"]
        end
    end

    P2 --> Public
    Public --> CSS
    Public --> IMG
    Public --> JS
    Public --> JSON
```

El proyecto está **estructurado** en varias **carpetas** y archivos para mantener una **organización clara** y facilitar el mantenimiento. Esta organización permite separar de manera eficiente la lógica del **servidor**, los archivos de _estilo_, los _scripts_ adicionales, los _recursos multimedia_ y la **base de datos**.

#### 🖥️ **Raíz del proyecto** (`**P2/**`)
 - Contiene el archivo **tienda.js**, que actúa como **servidor** web en **Node.js**. Este servidor gestiona las solicitudes **HTTP**, sirve los **archivos estáticos** y maneja la lógica principal de la **tienda online**.

#### 🌐 **Carpeta `public/`** (Archivos estáticos)
 - Contiene todos los **archivos** que el servidor debe **servir** a los **clientes**, organizados en varias **subcarpetas** según su tipo.

##### 🎨 **CSS (`public/css/`)**
Contiene las hojas de estilo que definen la apariencia visual de las diferentes páginas de la tienda:

- **`styless.css`**: Estilos generales de la _página principal_ de la tienda.
- **`styless_products.css`**: Estilos específicos para las _páginas de productos_.
- **`styles_error.css`**: Estilos para las _páginas de error_.
- **`styles_login_register.css`**: Estilos para las _páginas de inicio de sesión y registro_ de usuario.
- **`styles_carrito.css`**: Estilos para la _página del carrito_ de compras.
- **`styles_finalizar_pedido.css`**: Estilos para la _página de finalización de pedido_.
- **`styless_pedido_confirmado.css`**: Estilos para la _página de confirmación de compra exitosa_.
- **`styles_root.css`**: Estilos para la _página principal del panel de administración_.
- **`styles_lista_pedidos.css`**: Estilos para la página del _administrador_ donde se _visualizan los pedidos_.
- **`styles_new_product.css`**: Estilos para la página de _administración_ para _añadir nuevos productos_.
- **`styles_modificar_productos.css`**: Estilos para la página de _administrador_ donde se _listan los productos disponibles para modificar_.
- **`styles_editar_producto.css`**: Estilos para la página de _administrador_ de _edición de un producto_ específico.

🖼️ Imágenes (public/img/)
 - Carpeta destinada a almacenar las **imágenes** de los productos y otros **recursos gráficos** utilizados en la tienda.

📝 JavaScript (public/js/)
 - Contiene los scripts **JavaScript** que proporcionan interactividad y funcionalidades dinámicas:

- **`script.js`**: Archivo que gestiona **funciones específicas** de las distintas páginas de la tienda. Implementa la lógica del [**buscador**](#funciones-externas-scriptjs) utilizando **peticiones AJAX** para interactuar con el **servidor**. Esto permite que las búsquedas sean _dinámicas_ y rápidas.

📦 Base de datos (public/json/)
Almacena los datos de los productos de la tienda en formato **JSON**:

- **`tienda.json`**: **Base de datos** que contiene toda la información de los _productos disponibles_ para la venta, los _usuarios registrados_ y los _pedidos realizados_.

---
### Base de Datos

## 🗂️ Implementación de base de datos en JSON

Se ha desarrollado e integrado una **base de datos** mediante un archivo JSON (`tienda.json`). Este fichero almacena **tres grandes bloques** de información:

- **Usuarios:** Se guarda la **información** de los **usuarios** registrados, incluyendo _nombre de usuario_, _nombre real_, _correo electrónico_, _contraseña_. El sistema cuenta al menos con **dos usuarios iniciales**: uno con permisos de **administrador** (_root_) y otro **usuario estándar**.

- **Productos:** Cada producto disponible en la tienda incluye los **campos** de identificación requeridos (_nombre_, _descripción_, _precio_ y _stock_), además de **información adicional** para enriquecer la experiencia de compra: _descripción detallada_, _imágenes asociadas_ y dos nuevas propiedades (`Oferta` y `Novedad`) que permiten etiquetar productos destacados. Estas etiquetas se utilizan para [**filtrar**](#páginas-de-ofertas-y-novedades) dinámicamente los productos en la tienda mediante botones específicos.

- **Pedidos:** Se almacenan los **pedidos realizados** por los usuarios, registrando el _nombre_ del comprador, la _dirección de envío_, los _datos de tarjeta_ y el listado de _productos adquiridos_ en cada compra.

---
### Servidor Web
El **servidor web** está desarrollado en **Node.js**, concretamente con su **versión** _v22.14.0_, para la **FrikiShop**. El **servidor** se encarga de **servir archivos estáticos** (_HTML_, _CSS_, _JavaScript_ e _imágenes_), generar una **página de error** en caso de que un recurso no esté disponible, un producto no esté disponible, etc. Además, da _funcionalidad_ a las diferentes partes de la tienda, como: el **carrito**, el _Login_ o el _modo Administrador_. El **servidor**, por **especificaciones**, escuchará en el **puerto** `8001` y permitirá **acceder** a los archivos estáticos de la tienda que hay en la la carpeta `public`. El **servidor** se implementa en el archivo `tienda.js`, utilizando diferentes **módulos**.

#### Importación de módulos
```javascript
const fs = require('fs');
const http = require('http');
const path = require('path');
const { URL } = require('url');
const querystring = require('querystring');
const validator = require('validator');
const formidable = require('formidable');
```
Estos **módulos** permiten:
- `fs`: Permite **leer y escribir archivos**, como _CSS_, _imágenes_ y la **base de datos** `tienda.json`.
- `http`:  **Crea y gestiona el servidor HTTP** para manejar solicitudes y respuestas.
- `path`: Ayuda a **gestionar rutas** de archivos de manera segura y multiplataforma.
- `url`: **Analiza y maneja las URLs** de las solicitudes entrantes.
- `querystring`: **Convierte cadenas de texto** codificadas en **parámetros de consulta en objetos JavaScript**.
- `validator`: **Valida y limpia los datos del usuario**, como correos electrónicos o contraseñas.
- `formidable`: **Gestiona formularios**, especialmente _los que incluyen archivos adjuntos_, como imágenes.

#### Mapeo de Tipos MIME

Para asegurar que el contenido se sirva con el tipo correcto, se define un **mapeo** de extensiones de archivo a **tipos _MIME_**.
```javascript
const mimeTypes = {
    '.html': 'text/html',
    '.css': 'text/css',
    '.js': 'application/javascript',
    '.jpg': 'image/jpeg',
    '.jpeg': 'image/jpeg',
    '.png': 'image/png',
    '.gif': 'image/gif',
    '.ico': 'image/x-icon'
};
```
Esto permite que el navegador **renderice** correctamente cada tipo de archivo.

#### Servir Archivos Estáticos

Se define una función que maneja la **lectura** y **envío** de _archivos estáticos_.
```javascript
function servirArchivoEstatico(req, res, cookie = {}) {
    let filePath = path.join(PUBLIC_DIR, req.url);
    let ext = path.extname(filePath);
    let contentType = mimeTypes[ext] || 'application/octet-stream';

    fs.readFile(filePath, (err, data) => {
        if (err) {
            error(res, 'Error 404 - Página no encontrada', cookie); // Usar la función dinámica para el error
        } else {
            res.writeHead(200, { 'Content-Type': contentType });
            res.end(data);
        }
    });
}
```
- Si el archivo **existe**, **se envía** con el `Content-Type` adecuado.
- Si **no existe**, se devuelve una **página de error** personalizada con el mensaje _`Error 404 - Página no encontrada`_.

#### Creación del Servidor

El **servidor HTTP** está implementado utilizando el **módulo** `http` de **Node.js**. Este _servidor_ escucha en el **puerto 8001** y **maneja** las **solicitudes entrantes** en función de la **URL** y el **método HTTP** (GET, POST, etc.).

Las **solicitudes** se enrutan utilizando un `switch` que evalúa la **_URL_** y el método _**HTTP**_.
Las funciones específicas (como `mostrarFormularioNuevoProducto` o `guardarCambiosProducto`) se llaman según la _ruta_.

#### 1. **Rutas públicas** (usuarios no autenticados o clientes):
##### `/` o `/index.html` (`GET`): 
Sirve la **página principal** de la tienda con una lista de productos disponibles. 

##### `/producto/:id` (`GET`): 
Muestra la **página de detalles de un producto** específico identificado por su **`id`**.

##### `/ofertas` (`GET`): 
Muestra una página con los **productos** que tienen están en **"Oferta"**.

##### `/novedades` (`GET`): Muestra una página con los **productos** que tienen la etiqueta **"Novedad"**.

##### `/login`:
   - `GET`: **Muestra el formulario** de _inicio de sesión_.
   - `POST`: **Procesa el inicio de sesión** del usuario.

##### `/register`:
   - GET: **Muestra el formulario** de _registro_.
   - POST: **Procesa el registro** de un nuevo usuario.

##### `/logout` (`GET`): 
**Cierra la sesión** del usuario.

##### `/carrito` (`GET`): 
Muestra la **página del carrito** de compras del usuario.

##### `/modificar-carrito/:idProducto/:accion` (`POST`): 
**Modifica el carrito** del usuario **según la acción** (_aumentar_, _disminuir_, _eliminar_) para el producto con el **`idProducto`**.

##### `/agregar/:idProducto` (`POST`): **Añade un producto al carrito** del usuario.

##### `/finalizar-pedido`:
   - `GET`: Muestra el **formulario para finalizar el pedido**.
   - `POST`: **Procesa el pedido** del usuario.

##### `/buscar-autocompletado` (`GET`): 
Devuelve una **lista de productos** que coinciden con el **término de búsqueda** para autocompletado.

##### `/buscar` (`GET`): Muestra una **página con los resultados de búsqueda** de productos que _coinciden con el término ingresado_.

#### 2. **Rutas de administración** (solo para el _usuario root_)
##### `/admin` (`GET`): 
Muestra el **panel de administración** con opciones para _gestionar_ productos y pedidos.

##### `/admin/pedidos` (`GET`): 
Muestra una **lista de pedidos pendientes**.

##### `/admin/nuevo-producto`:
   - `GET`: **Muestra el formulario** para _añadir un nuevo producto_.
   - `POST`: **Procesa el formulario** para _añadir un nuevo producto_.

##### `/admin/modificar-productos` (`GET`): 
Muestra una **lista de productos** con opciones para **editarlos** o **eliminarlos**.

##### `/admin/eliminar-producto/:id` (`POST`): 
**Elimina un producto** identificado por su `id`.

##### `/admin/editar-producto/:id`:
   - `GET`: **Muestra el formulario** para _editar un producto_ específico.
   - `POST`: **Procesa los cambios realizados** en el producto.

#### Cookies
Las **cookies** se utilizan para:

- **Autenticación**: Identificar si el usuario es un administrador (root) o un cliente normal.
- **Carrito de compras**: Almacenar los productos seleccionados por el usuario.

**Parseo de cookies**: La función `parseCookies` extrae las **cookies** de la **cabecera de la solicitud** y las convierte en un **objeto clave-valor**.

#### Funciones
#### **1. Funciones de administración:**
##### `mostrarPaginaRoot`: 
   - Genera y renderiza la _página principal_ del _panel de administración_.
   - Incluye _botones_ para acceder a la _lista de pedidos_, _añadir productos_ y _modificar productos_.
   - Tiene un botón para _cerrar sesión_ como _Administrador_.
##### `mostrarPedidosPendientes`:
   - Genera y envía una _tabla con los pedidos pendientes_.
   - Cada pedido incluye información como el _nombre del cliente, dirección, productos, total_ y _fecha_.
##### `mostrarFormularioNuevoProducto`: 
   - Genera y envía un _formulario para añadir un nuevo producto_.
   - Incluye diversos _campos_ como nombre, descripción, precio, stock e imágenes.
##### `procesarNuevoProducto`: 
   - Procesa los datos enviados desde el formulario de nuevo producto.
   - Incluye un _control de errores_, para que sea _obligatorio_ introducir todos los campos excepto el de _Tamaño_.
   - Guarda el producto en la _base de datos JSON_ y redirige al _panel de administración_.
##### `mostrarPaginaModificarProductos`: 
   - Genera y envía una _tabla con todos los productos_.
   - Incluye botones para _editar o eliminar_ cada uno de los productos.
##### `mostrarFormularioEditarProducto`:
   - Genera y envía un _formulario para editar un producto_ específico.
   - Precarga los datos actuales del producto en los campos del formulario.
##### `guardarCambiosProducto`: 
   - Procesa los datos enviados desde el _formulario de edición_ de producto.
   - Actualiza el producto en la _base de datos JSON_ y redirige a la página de modificación de productos.
##### `eliminarProducto`: 
   - _Elimina un producto_ identificado por su `id` de la _base de datos JSON_.
   - Devuelve una _respuesta_ indicando el éxito o el fallo de la operación.

#### 2. Funciones de usuario:
##### `generarPaginaPrincipal`: 
   - Lee los datos de los productos desde el archivo JSON.
   - Genera y envía la _página principal_ de la _tienda_, iterando sobre los productos para generar un bloque **HTML** para cada uno.
   - Incluye una _lista de productos_ con opciones para ver más detalles, al igual que las opciones de _Login_ o _Carrito_ con una la barra superior 
     según el estado de autenticación del usuario.
##### `generarPaginaProducto`: 
   - Genera y envía la _página_ de detalles de un _producto_ específico.
   - Incluye información como imágenes, descripción, precio y stock.
##### `generarPaginaFiltrada`:
   - Genera una página que muestra _productos filtrados_ según un criterio específico (por ejemplo, _"Oferta"_ o _"Novedad"_) y un valor asociado (por 
     ejemplo, "Sí").
   - Filtra los productos de la _base de datos JSON_ que coinciden con el criterio y valor proporcionados.
##### `mostrarLogin`:
   - Genera y envía el _formulario de inicio de sesión_, que permite al usuario ingresar su nombre de usuario y contraseña.
##### `handleLogin`:
   - Maneja el _inicio de sesión_ de un usuario.
   - Procesa los datos enviados desde el formulario de inicio de sesión.
   - Verifica si el usuario _existe_ en la _base de datos_ y si las credenciales son correctas. Si el usuario `es válido`, guarda una `cookie` con los 
     datos del usuario y redirige a la página correspondiente (panel de administración si es _root_, página principal si es _cliente_). Si las 
     credenciales son _incorrectas_, muestra un mensaje de _error_.
   - Si el usuario es un _cliente_, accede a la _base de datos_ para _recuperar el carrito_, en el caso de que lo haya.
##### `mostrarRegistro`:
   - Genera y envía el _formulario de registro_, que permite al usuario ingresar su nombre real, nombre de usuario, correo electrónico y contraseña para 
     registrarse.
##### `handleRegister`:
   - Maneja el _registro_ de un _nuevo usuario_.
   - Procesa los datos enviados desde el formulario de registro.
   - Verifica si el nombre de usuario ya existe en la base de datos. Si el nombre de usuario _es único_, _guarda los datos_ del nuevo usuario en la base 
     de datos y redirige al formulario de inicio de sesión. Si el _nombre de usuario ya existe_, muestra un mensaje de _error_.
##### `handleLogout`:
   - Maneja el _cierre de sesión_ de un usuario.
   - _Elimina la cookie_ del usuario.
   - Si el usuario tiene un carrito, _guarda el contenido_ del carrito en la _base de datos_.
   - Redirige al usuario a la página principal.
##### `generarPaginaCarrito`: 
   - Genera y envía la _página del carrito_ de compras del usuario.
   - Muestra los productos en el carrito, su cantidad y el total.
##### `agregarAlCarrito`:
   - _Añade un producto al carrito_ del usuario.
   - Verifica si el usuario está _autenticado_. 
   - Si el producto _no está_ en el carrito, _lo añade_ con una cantidad inicial de 1.
   - Si el producto ya _está_ en el carrito, _incrementa su cantidad_.
   - Actualiza la _cookie_ del usuario con el contenido del carrito.
   - Responde con un _mensaje_ según si se ha añadido bien el producto o no.
##### `modificarCarrito`:
   - _Modifica el carrito_ del usuario según la acción (_aumentar_, _disminuir_, _eliminar_).
   - _Actualiza la cookie_ del carrito.
##### `mostrarFormularioPedido`:
   - Genera y envía el _formulario para finalizar un pedido_.
   - Verifica si el _usuario está autenticado_ y si el _carrito no está vacío_.
   - Calcula el _total del pedido_ y muestra los productos en el carrito.
   - Incluye _campos_ para ingresar la _dirección de envío_, _número de tarjeta_, _CVV_ y _fecha de expiración_.
   - Incluye _control de errores_, si hay errores en los datos ingresados, los muestra junto a los campos correspondientes.
##### `procesarPedido`: 
   - _Procesa el pedido_ del usuario.
   - _Valida los datos_ de envío y pago, _actualiza el stock de los productos_ y _guarda el pedido en la base de datos_.
##### `buscarProductos`:
   - Devuelve una _lista de productos_ en formato JSON que coinciden con el _término de búsqueda_.
##### `generarPaginaResultados`:
   - Genera y envía una _página con los resultados de búsqueda_ de productos.

#### 3. Funciones auxiliares:
##### `error`: 
   - Genera y envía una _página de error_ con un _mensaje personalizado_ que recibe por parámetros.
   - Incluye opciones para volver a la página principal o iniciar sesión.
##### `productoNoEncontrado`:
   - Genera una página de error personalizada cuando _no se encuentra un producto específico al hacer una búsqueda_.
   - Envía una página HTML con un mensaje indicando que no se encontraron productos que coincidan con la búsqueda cuando un producto solicitado por ID no 
     existe en la base de datos.
##### `verificarRoot`:
   - Verifica si el usuario autenticado es el _Administrador_ (root).
   - Devuelve true si el usuario es root, de lo contrario, devuelve false.

#### Funciones externas (`script.js`)
Como se ha mencionado, implementa la lógica del **buscador** con _autocompletado_ utilizando **peticiones AJAX** para interactuar con el servidor. Las funcióones encargada son:

##### `buscarProductos`
Antes de realizar una _nueva búsqueda_, la función **limpia las sugerencias previas** para evitar duplicados. A continuación, **valida** el _término de búsqueda_: si este tiene **menos de tres caracteres**, **no se realiza la búsqueda** y se ocultan las sugerencias para mantener una interfaz limpia. Si el **término es válido**, se realiza una **petición AJAX** utilizando `fetch`, enviando una solicitud `GET` al _endpoint_ `/buscar-autocompletado` con el término como parámetro. Al procesar la respuesta, si esta es exitosa (`response.ok`), se convierte a formato **_JSON_** y se verifica si existen productos. En caso de haber resultados, se **generan** dinámicamente elementos `<div>` para cada producto y se añaden al contenedor de sugerencias; si no hay productos disponibles, se ocultan las sugerencias.

```javascript
const buscarProductos = async (termino) => {
    sugerencias.innerHTML = ""; // Limpiar sugerencias previas

    if (termino.length < 3) {
        sugerencias.style.display = "none"; // Ocultar si el término es menor a 3 caracteres
        return;
    }

    try {
        const response = await fetch(`/buscar-autocompletado?termino=${encodeURIComponent(termino)}`);
        if (response.ok) {
            const productos = await response.json();
            if (productos.length > 0) {
                productos.forEach(producto => {
                    const div = document.createElement("div");
                    div.textContent = producto.nombre;
                    div.onclick = () => window.location.href = `/producto/${producto.id}`;
                    sugerencias.appendChild(div);
                });
                sugerencias.style.display = "block"; // Mostrar sugerencias
            } else {
                sugerencias.style.display = "none"; // Ocultar si no hay resultados
            }
        } else {
            console.error("Error al buscar productos");
        }
    } catch (error) {
        console.error("Error:", error);
    }
};
```

##### `realizarBusqueda`
Realiza una **búsqueda** en tiempo real (_autocompletado_) desde que se introduce un **tercer carácter** (_especificaciones_) mientras el usuario escribe en el campo de búsqueda. El **flujo de ejecución** de la función de búsqueda comienza obteniendo el _valor_ introducido en el _campo de entrada_, **eliminando** cualquier _espacio en blanco_ tanto al inicio como al final del texto. A continuación, **se valida** el término de búsqueda: si el término tiene **menos de tres caracteres**, no se procede a realizar la búsqueda para garantizar resultados relevantes y evitar consultas innecesarias (_especificaciones_). En caso de que el **término sea válido**, el usuario es redirigido al _endpoint_ `/buscar`, pasando el término de búsqueda como **parámetro en la URL**.

```javascript
const realizarBusqueda = () => {
    const termino = searchInput.value.trim();
    if (termino.length >= 3) {
        window.location.href = `/buscar?termino=${encodeURIComponent(termino)}`;
    }
};
```

**Relación con las funciones del servidor**

`buscarProductos`([_servidor_](#buscarproductos)):
   - _Endpoint_: `/buscar-autocompletado`.
   - Recibe el **término de búsqueda** y devuelve una **lista de productos** que coinciden con el término.

`generarPaginaResultados`([_servidor_](#generarpaginaresultados)):
   - _Endpoint_: /buscar.
   - Genera una **página HTML con los resultados de búsqueda** completos.

#### Iniciar el Servidor

Finalmente, se **inicia** el servidor en el **puerto _8001_**.
```javascript
server.listen(8001, () => {
    console.log('🚀 Servidor en marcha en http://localhost:8001');
});
```
Acceder a `http://localhost:8001` según como se ha explicado en [Manual de Usuario](#Manual-de-Usuario).

---
### Front-end
El **front-end** de la tienda en línea **_**FrikiShop**_** está compuesto por:
- **HTML5** para la estructura.
- **CSS3** con para el estilo.
- **JavaScript** para la interactividad.

### Páginas de Usuario

#### Secciones comunes en la mayoría de las páginas de usuario.

![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P2/wiki/secciones_paginas_comunes.png?raw=true)

1. **Barra Superior**:
- _Logo_: Un enlace al inicio con el logo de la tienda.
- _Buscador_: Un campo de entrada para buscar productos con autocompletado.
- _Inicio_: Enlace a la página principal.
- _Login/Logout_: Muestra "Log-In" si el usuario no está autenticado o "Log-Out" con el nombre del usuario si está autenticado.
- _Carrito_: Enlace al carrito de compras.

2. **Barra de navegación**:
   - _Ofertas_: Página que muestra productos en oferta.
   - _Novedades_: Página que muestra los productos más recientes.

Con estas partes de las páginas se pueden realizar varias **acciones**:

1. **Buscar productos**:

Escribir en el campo de [**búsqueda**](#funciones-externas-scriptjs) activa el _autocompletado_, mostrando sugerencias en _tiempo real_.
Presionar `Enter` o hacer clic en el _botón de búsqueda_ redirige a la página de resultados. Además, se puede acceder a la página de un producto específico si se selecciona desde la lista que sale al realizar la búsqueda.

2. **Navegar a otras páginas**:

   - _Ofertas_: Muestra los productos en `Oferta`.
   - _Novedades_: Muestra los _productos más recientes_.
   - _Carrito_: Muestra el contenido del _carrito de compra_.
   - Personalización según el usuario (_Login/Logout_):
      - Si el usuario **está autenticado** se muestra su **nombre** en la barra superior y aparece la opción `Log-Out` en lugar de `Log-In`.
      - Si **no** se está **autenticado**, se muestra la opción `Log-In`.

#### Página Principal

![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P2/wiki/pagina_principal_tienda.png?raw=true)

La **página principal** se genera **dinámicamente** en el _servidor_ utilizando la función [`generarPaginaPrincipal`](#generarpaginaprincipal). Está formada por las [secciones comunes](#secciones-comunes-en-la-mayoría-de-las-páginas) y además:

- _Lista de productos_ disponibles en la tienda.

Desde la **página principal**, los usuarios pueden realizar diferentes **acciones**:

1. Las propias de las [secciones comunes](#secciones-comunes-en-la-mayoría-de-las-páginas).

2. **Ver detalles de un producto**: Al hacer clic en la _imagen_ o en el botón `Ver más` de un **producto** se redirige a la [_página de detalles_](#páginas-de-productos) del producto.

El **estilo** que define el diseño general de la página está en `styless.css`:

- Fuente principal estilo _arcade-neón_.
- Colores predominantes: tonos oscuros con neón.
- Diseño _responsive_ con `grid` y `flexbox` para la organización de elementos.
- Efectos visuales.

#### Páginas de Productos

![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P2/wiki/pagina_producto_tienda.png?raw=true)

La **página de un producto** se genera **dinámicamente** en el **servidor** utilizando la función [`generarPaginaProducto`](#generarpaginaproducto). Cada página de **producto** incluye:

- **Detalles del producto**: _Nombre_, _descripción_, _precio_, _botón de compra_  y _botón de inicio.
- **Galería de imágenes** con distintas vistas del producto gracias a la galería de imágenes.
- **Estilos específicos** aplicados mediante _styles_products.css_.
- **Responsive**. **Compatible** con otros **dispositivos**.

Además, al igual que en la [**página principal**](#página-principal), desde la **página de un producto** se pueden realizar diversas **acciones**:

1. Las propias de las [secciones comunes](#secciones-comunes-en-la-mayoría-de-las-páginas).

2. Agregar al carrito: Si el producto tiene **stock disponible**, el usuario puede hacer clic en el botón [`Agregar al carrito`](#agregaralcarrito) para añadirlo al **carrito**. En caso contrario, **sin stock**, el **botón** estará **deshabilitado**.

#### Páginas de Ofertas y Novedades

![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P2/wiki/pagina_ofertas_tienda.png?raw=true)

Las **páginas filtradas**, muestran productos que cumplen con un criterio específico: productos en **Oferta** o productos que son **Nuevos**. Estas páginas permiten a los usuarios explorar categorías destacadas de la tienda de manera rápida y sencilla. Se generan **dinámicamente** en el **servidor** utilizando la función [`generarPaginaFiltrada`](#generarpaginafiltrada). Tienen una **estructura** similar a la **página principal**, pero con un **contenido filtrado** según el criterio seleccionado.

#### Páginas de error

| ![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P2/wiki/producto_error.png?raw=true) | ![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P2/wiki/producto_no_encontrado.png?raw=true) |
|----------------------------------|----------------------------------|

Las **páginas de error** se utilizan para informar al usuario cuando ocurre un **problema en la navegación** o en las **operaciones realizadas** en la tienda. Hay **dos tipos** principales de páginas de error:

1. **Página de error genérica**: Generada **dinámicamente** por el por la función del **servidor** [`error`](#error). Se utiliza para mostrar **mensajes de error personalizados**, como el _error 404_ o problemas de acceso.
2. **Página de producto no encontrado**: Generada **dinámicamente** por el por la función del **servidor** [`productoNoEncontrado`](#productonoencontrado). Se utiliza específicamente cuando un **producto solicitado** (por el **buscador**) **no existe** en la **base de datos**.

Ambas páginas comparten una **estructura similar**, con pequeñas diferencias en el contenido mostrado:

- **Mensaje de error personalizado** con **imagen** y _opción_ para volver a la [_página principal_](#página-principal).
- **Estilos diferenciados** para destacar el error.

#### Páginas de Login y Registro

| ![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P2/wiki/pagina_login.png?raw=true) | ![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P2/wiki/pagina_registro.png?raw=true) |
|----------------------------------|----------------------------------|

Las **páginas de Login y Registro** se generan **dinámicamente** en el **servidor** utilizando las _funciones_ [`mostrarLogin`](#mostrarlogin) y [`mostrarRegistro`](#mostrarregistro). Dichas páginas permiten a los usuarios **autenticarse** en la tienda o **crear una nueva cuenta**. La **estructura** de ambas páginas son similares:

1.  _Encabezado_:

   - _Logo_: Un enlace al _inicio_ con el logo de la tienda.
   - _Navegación_: **Enlaces** a la [**página principal**](#página-principal) y a la **página de registro** (si se está en la página de _Login_) o la de 
     **inicio de sesión** (si se está en la página de _Registro_).

2. _Formulario_: Según la página se tiene unos **campos** u otros:

   - **Login**:
      - Nombre de usuario.
      - Contraseña.
      - Botón para enviar el formulario.
      - Mensajes de error: Si las _credenciales son incorrectas_, se muestra un mensaje de error.

   - **Registro**:
      - Nombre real.
      - Nombre de usuario.
      - Correo electrónico.
      - Contraseña.
      - Botón para enviar el formulario.
      - Mensajes de error: Si el nombre de _usuario ya existe_, se muestra un mensaje de error.

Las acciones que se pueden realizar desde estas páginas son:

1. Volver a la [**página de inicio**](#página-principal).

2. **Iniciar sesión** manejado por la función [`handleLogin`](#handlelogin) o **crear una cuenta** según la función [`handleRegister`](#handleregister).

#### Página del Carrito

![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P2/wiki/pagina_carrito.png?raw=true)

La **página del carrito** se genera **dinámicamente** en el **servidor** utilizando la _función_ [`generarPaginaCarrito`](#generarpaginacarrito). La **página del carrito** permite a los usuarios **ver los productos** que _han añadido_ al carrito, **modificar** las _cantidades_, **eliminar** _productos_ y **proceder** al _proceso de compra_. La página del **carrito** tiene las siguientes **secciones**:

1. Las propias de las [secciones comunes](#secciones-comunes-en-la-mayoría-de-las-páginas).

2. Sección principal (_3 variantes_):

   - _Carrito sin estar autenticado_: Si se accede al carrito _sin haber iniciado sesión_, se muestra en _mensaje_ de `Acceso denegado` debido a que es necesario estar autenticado para tener y ver el carrito.

   - _Carrito vacío_: Si el carrito está _vacío_, se muestra un _mensaje_ indicando que _no hay productos_ en el carrito y un botón para volver a la tienda.

   - _Carrito con productos_: Si el carrito _tiene_ productos dentro, se muestra una _lista de productos_ añadidos al carrito, con detalles como: imagen del producto, nombre del producto, cantidad, precio unitario, subtotal (cantidad × precio), botones para modificar la cantidad o eliminar productos, precio total y un botón para proceder al pedido, [`Realizar Pedido`](#mostrarformulariopedido).

Desde la página del carrito, los usuarios pueden realizar las siguientes acciones:

1. Las propias de las [secciones comunes](#secciones-comunes-en-la-mayoría-de-las-páginas).

2. [**Modificar la cantidad**](#modificarcarrito) de un producto: _Aumentar_ o _disminuir_ la **cantidad** de un producto en el carrito. Si la _**cantidad** llega a 0_, el producto se **elimina automáticamente**.

3. [**Eliminar**](#modificarcarrito) un producto.

4. Proceder al pedido: Hacer _clic_ en el botón [`Realizar Pedido`](#mostrarformulariopedido) para ir al [_formulario de pedido_](#página-de-finalizar-pedido-y-confirmación-de-compra).

#### Página de Finalizar Pedido y Confirmación de Compra

![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P2/wiki/pagina_finalizar_pedido.png?raw=true)

Las páginas se generan **dinámicamente** en el **servidor** utilizando las _funciones_ [`mostrarFormularioPedido`](#mostrarformulariopedido) y [`procesarPedido`](#procesarpedido). La **página de finalizar pedido** permite a los usuarios **completar** su **compra** proporcionando _información de envío y pago_. Esta formada por:

1. El **encabezado**, que son las partes de las [secciones comunes](#secciones-comunes-en-la-mayoría-de-las-páginas).

2. **Formulario de pedido**:
   - _Lista de productos en el carrito_ con detalles como:
      - Imagen del producto.
      - Nombre del producto.
      - Cantidad.
      - Precio unitario.
      - Subtotal.
   - _Campos_ para completar:
      - Dirección de envío.
      - Número de tarjeta.
      - CVV.
      - Fecha de expiración.
   - _Botón_ para confirmar el pedido.

3. **Mensajes de error**: Si hay errores en los _datos ingresados_, se muestran _mensajes_ específicos junto a los _campos_ correspondientes.

En esta página se pueden realizar diferentes acciones:

1. Las propias de las [secciones comunes](#secciones-comunes-en-la-mayoría-de-las-páginas).

2. Realizar el pedido (_Completar el formulario de pedido_): Introducir la _dirección de envío_, _número_, _CVV_ y _fecha de expiración_ de la _tarjeta_.
Una vez rellenos los **campos**, hacer _clic_ en [`Confirmar Pedido`](#procesarpedido) para **procesar** el pedido.

Una vez que el pedido se **procesa correctamente**, se muestra una **página de confirmación** de compra que informa al usuario que su _pedido ha sido realizado con éxito_.

![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P2/wiki/pagina_pedido_realizado.png?raw=true)


### Posibles Flujos según las Acciones Elegidas como Usuario
Una vez entendidas todas las páginas y las acciones que se pueden realizar en cada una de ellas, se puede ver un diagrama de los caminos que se pueden tomar desde cada una de estas páginas.

```mermaid
graph TD
    A[Inicio] --> B[Solicitud HTTP]
    B --> C{¿Es admin?}
    C -->|No| D{¿Ruta válida?}
    C -->|Sí| E[Redirigir a /admin]
    D -->|No| F[Mostrar error 404]
    D -->|Sí| G{Ruta específica}
    
    %% Páginas principales
    G -->|Página principal| H[Servir página principal]
    G -->|Ofertas| I[Servir página de ofertas]
    G -->|Novedades| J[Servir página de novedades]
    G -->|Resultados de búsqueda| K[Servir página filtrada]
    G -->|Página de producto| L[Servir página del producto]
    G -->|Carrito| M{¿Está logeado?}
    M -->|No| N[Mostrar login]
    M -->|Sí| O{¿Carrito vacío?}
    O -->|Sí| P[Mostrar carrito vacío]
    O -->|No| Q[Servir página del carrito]
    G -->|Login| N
    G -->|Registro| R[Mostrar formulario de registro]

    %% Acciones comunes
    H --> S[Acciones comunes]
    I --> S
    J --> S
    K --> S
    L --> S
    Q --> S
    N --> S
    R --> S
    P --> S

    %% Detalle de acciones comunes
    S -->|Pinchar en inicio| H
    S -->|Pinchar en carrito| M
    S -->|Pinchar en login| N
    S -->|Pinchar en logout| T[Cerrar sesión y redirigir a inicio]
    S -->|Pinchar en producto| L

    %% Página de producto
    L --> U{Acción en producto}
    U -->|Agregar al carrito| V{¿Está logeado?}
    V -->|No| N
    V -->|Sí| W[Añadir producto al carrito]
    U -->|Volver a inicio| H

    %% Página del carrito vacío
    P --> X[Acción en carrito vacío]
    X -->|Ir a inicio| H

    %% Página del carrito lleno
    Q --> Y{Acción en carrito lleno}
    Y -->|Modificar cantidad| Z[Actualizar carrito]
    Y -->|Eliminar producto| AA[Actualizar carrito]
    Y -->|Finalizar pedido| AB{¿Carrito vacío?}
    AB -->|Sí| AC[Mostrar error: carrito vacío]
    AB -->|No| AD[Mostrar formulario de pedido]

    %% Formulario de pedido
    AD --> AE{Validar datos}
    AE -->|Datos válidos| AF[Procesar pedido]
    AE -->|Datos inválidos| AD

    %% Página de éxito
    AF --> AG[Mostrar página de éxito]

    %% Login y registro
    N --> AH{Acción en login}
    AH -->|Iniciar sesión| AI{¿Credenciales válidas?}
    AI -->|No| N[Mostrar error en login]
    AI -->|Sí| AJ{¿Es root?}
    AJ -->|No| H[Redirigir a página principal]
    AJ -->|Sí| E[Redirigir a /admin]
    AH -->|Ir a registro| R

    R --> AK{Acción en registro}
    AK -->|Registrarse| AL{¿Datos válidos?}
    AL -->|No| R[Mostrar error en registro]
    AL -->|Sí| N[Redirigir a login]
    AK -->|Ir a login| N
```


### Páginas de Administrador
Las **páginas del administrador** permiten **gestionar** la tienda, incluyendo la visualización de [**pedidos pendientes**](#página-pedidos-pendientes), la [**adición**](#página-para-añadir-un-nuevo-producto) de nuevos **productos** y la [**modificación o eliminación**](#página-para-modificar-productos) de productos existentes. Estas páginas están **restringidas** únicamente al usuario con privilegios de **Administrador**.

Para **acceder** a ellas, es necesario [**iniciar sesión**](#páginas-de-login-y-registro) con las **credenciales** del **Administrador**. Las cuales son:
- **Usuario**: _root_
- **Contraseña**: _admin123_

Todas las páginas tienen la opción de `cerrar sesión` como **Administrador** para volver a la **página de inicio** de la tienda.

#### Página Panel de Administración

![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P2/wiki/pagina_root_panel_administracion.png?raw=true)

Página creada mediante la _función_ [`mostrarPaginaRoot`](#mostrarpaginaroot). Es la página principal de administración. Desde ella se puede navegar a las diferentes opciones que tiene el _root_ mediante los botones:
- **Pedidos pendientes** --> `/admin/pedidos`.
- **Añadir nuevo producto** --> `/admin/nuevo-producto`.
- **Modificar productos** --> `/admin/modificar-productos`.

#### Página Pedidos Pendientes 

![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P2/wiki/pagina_root_pedidos_pendientes.png?raw=true)

Página creada mediante la _función_ [`mostrarPedidosPendientes`](#mostrarpedidospendientes). Esta página enseña una **tabla de pedidos pendientes**. Esta lista de pedidos pendientes se crea extrayendo de la **base de datos** los _campos_ que correspondes con las siguientes columnas:
- Nombre del cliente.
- Dirección de envío.
- Productos (nombre y cantidad).
- Total del pedido.
- Fecha del pedido.

#### Página para Añadir un Nuevo Producto

![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P2/wiki/pagina_root_a%C3%B1adir_producto.png?raw=true)

Página creada mediante la _función_ [`mostrarFormularioNuevoProducto`](#mostrarformularionuevoproducto) y con funcionalidad gracias a [`procesarNuevoProducto`](#procesarnuevoproducto). Esta página está formada por un **formulario** que, al completar con los **campos** correctos y enviarlo se introducen en la **base de datos**, creando un **nuevo producto** que se mostrará en la [**página principal**](#página-principal) de la **_FrikiShop_**. Los campos requeridos son:
- Nombre.
- Mini descripción.
- Oferta (_Sí/No_).
- Novedad (_Sí/No_).
- Descripción.
- Tamaño (_opcional_).
- Precio.
- Stock.
- Imágenes (_pueden subirse múltiples_).

#### Página para Modificar Productos

![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P2/wiki/pagina_root_modificar_productos.png?raw=true)

Página creada mediante la _función_ [`mostrarPaginaModificarProductos`](#mostrarpaginamodificarproductos) y con funcionalidad gracias a [`mostrarFormularioEditarProducto`](#mostrarpaginamodificarproductos) y [`eliminarProducto`](#eliminarproducto). Desde esta página se pueden **observar** todos los **productos** que hay en la **base de datos**, **modificar** cualquiera de los productos existentes o **eliminar** algún producto. 

- Para su [**eliminación**](#eliminarproducto) solo es necesario **pulsar** en el _icono_ ❌ y **confirmar** que se quiere eliminar el producto en cuestión.

- Para **editar** cualquier producto, hay que **hacer clic** en el _icono_ ✏️. De esta forma se redirigirá a la página donde está el formulario para [editar un producto](#página-para-editar-un-producto) (`/admin/editar-producto/:id`).


#### Página para Editar un Producto

![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P2/wiki/pagina_root_editar_producto.png?raw=true)

Página creada mediante la _función_ [`mostrarFormularioEditarProducto`](#mostrarpaginamodificarproductos) y con funcionalidad mediante la función [`guardarCambiosProducto`](#guardarcambiosproducto). Esta página muestra un **formulario** con los datos actuales del producto que se quiere **modificar**. Dicho formulario sirve para **editar** cualquiera de los **campos** de un producto, como el _precio_, el _nombre_ o el _stock_. A parte del formulario, hay dos **botones**:
- **Guardar cambios**: Actualiza los datos del producto en la base de datos.
- **Cancelar**: Redirige a la página de modificación de productos sin guardar cambios.

Tras pulsar cualquiera de los dos botones en **necesario confirmar** que se quiere realizar dicha **acción**.

### Posibles Flujos según las Acciones Elegidas como Administrador
El redireccionamiento entre páginas según las acciones realizadas, se puede observar en el siguiente diagrama:

##### Usuario Administrador
```mermaid
graph TD
    A[Inicio] --> B[Solicitud HTTP]
    B --> C{¿Es admin?}
    C -->|No| D[Redirigir a página principal]
    C -->|Sí| E{¿Ruta válida?}
    E -->|No| F[Mostrar error 404]
    E -->|Sí| G{Ruta específica}

    G -->|Panel de administración| H[Servir página de administración]
    H --> I{Acción}
    I -->|Ver pedidos| J[Servir lista de pedidos]
    I -->|Añadir producto| K[Mostrar formulario de nuevo producto]
    K --> L[Procesar nuevo producto]
    I -->|Modificar productos| M[Servir lista de productos]
    M --> N{Acción en producto}
    N -->|Editar producto| O[Mostrar formulario de edición]
    O --> P[Guardar cambios en producto]
    N -->|Eliminar producto| Q[Eliminar producto]

    G -->|Pedidos pendientes| J
    G -->|Nuevo producto| K
    G -->|Modificar productos| M
    G -->|Editar producto| O
    G -->|Eliminar producto| Q
```

---
## Mejoras
### 📂 _**Organización**_ del proyecto en carpetas  
Se ha [**estructurado**](#organización-del-proyecto) el proyecto en distintas **carpetas** para mejorar la organización y facilitar la gestión de archivos.   

### ✨ Filtro de productos por _Oferta_ y _Últimas Novedades_
Se ha incorporado la opción de marcar productos como `Oferta` o `Últimas Novedades`. Además, se han añadido botones que permiten **filtrar** los productos mostrados según estas **categorías**, facilitando a los usuarios encontrar rápidamente las _promociones_ o las _últimas incorporaciones_.

### 🔒 _Autenticación_ con usuario y contraseña
Se ha implementado un sistema de **inicio de sesión** para que los usuarios puedan acceder a su cuenta mediante nombre de **usuario** y **contraseña**.

### 📝 _Registro_ de nuevos usuarios
Se ha habilitado una opción para que los usuarios puedan **crear una nueva cuenta** mediante un _formulario_ de registro.

### 📦 _Control de stock_ en tiempo real
Cuando se **realiza exitosamente un pedido**, se **actualiza el _stock_** en la **base de datos**, _decrementándolo_. Además, si el _stock_ de un producto llega a **0**, el botón de `Añadir al carrito` queda **deshabilitado** automáticamente.

### 🛒 _Modificación del carrito_
Los usuarios pueden **aumentar** o **disminuir** la **cantidad** de productos en su carrito o **eliminar** productos directamente desde él.

### 🚪 Logout (_cerrar sesión_)
Se ha añadido la funcionalidad para que los usuarios puedan cerrar su sesión de forma segura.

### ⚠️ Páginas de error personalizadas
Se ha mejorado el manejo de errores, mostrando **páginas personalizadas** basadas en el tipo de error o mensaje recibido.

### 📝 Validación de formularios
Se **valida** que todos los **campos** de los **formularios** (_inicio de sesión_, _registro_, _realizar pedido_, etc.) estén correctamente rellenados antes de procesarlos, garantizando la integridad de los datos.

### 👑 Páginas especiales de _Administrador_
El usuario con privilegios de administrador (_root_) tiene acceso a **páginas exclusivas** donde podrá:
- 📋 Ver el **listado de pedidos pendientes** realizados por los usuarios.
- ➕ **Añadir nuevos productos** a la tienda.
- 📝 **Editar** o **eliminar** productos existentes.

---
## Licencia
[![](https://raw.githubusercontent.com/dsanta2021/LTAW-Practicas/c350bc1d51084cee6a1cf4d64beeffb8600e0e4b/P0/P0-2/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en)
