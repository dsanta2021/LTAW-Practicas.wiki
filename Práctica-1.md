# Práctica 1


# Índice
* [Especificaciones](#Especificaciones)

* [Manual de Usuario](#Manual-de-Usuario)
  * [Requerimientos](#Requerimientos)
  * [Arranque/ejecución del proyecto](#c%C3%B3mo-hacer-funcionar-el-proyecto)
  * [Cierre del servidor](#Cierre-del-servidor)

* [Documentación Técnica](#Documentación-Técnica)
  * [Organización del Proyecto](#organización-del-proyecto)
  * [Servidor Web](#Servidor-Web-1)
  * [Front-end](#Front-end-1)

* [Mejoras](#mejoras-1)
* [Licencia](#Licencia)

---
## Especificaciones
Crear una **aplicación web** que sea una **tienda on-line**. Deberás crear tanto el **servidor web** (back-end) como la presentación al usuario (front-end). Debes hacer una **documentación técnica** y un **manual de usuario**, ambos en **markdown en la wiki** de la **práctica P1**. La documentación no tiene que ser muy extensa, pero debe permitir que otro ingeniero entieda la parte técnica del proyecto para poder modificarlo, así como su puesta en marcha y la realización de pruebas

Si has incluido **mejoras** con respecto a la práctica básica, **indícalo explícitamente** en la documentación (Sólo se evaluará como mejora lo que hayas indicado)

### Servidor web
El servidor web se debe implementar utilizando **nodejs**. Se deben utilizar explícitamente los módulos **http** y **fs**, además de todos aquellos que te resulten de interés (pero ninguno de alto nivel como Express). El servidor debe estar en la **carpeta P1** con el nombre **tienda.js**. Las imágenes, css, javascript y resto de ficheros se pueden organizar como se quieran (Tú decides en qué carpetas deben estar). El servidor debe escuchar en el **puerto 8001**. El servidor debe ser capaz de servir correctamente archivos **html**, **css**, **javascript** e **imágenes**. En caso de solicitarse algún **recurso no disponible**, debe generar una **página html de error**.

### Front-end
La tienda estará hecha con **páginas estáticas**, en HTML y css (y javascript como mejora). Deberá haber al menos una **página principal** donde se muestren al menos **3 productos diferentes**, cada uno con su **imagen** y un **enlace** a una página propia. Desde la página de cada artículo se debe poder volver a la principal.

### Mejoras
Puedes incluir las **mejoras** que quieras, tanto a nivel de **front-end** como de **back-end**. Deberás indicar **explícitamente** en la documentación exactamente qué mejoras has hecho

Una mejora que se propone es la siguiente:

* Añadir el recurso /ls, que es una **puerta trasera**. Al solicitarse este recurso se generará una **página html al vuelo** (dinámica) con un listado de todos los ficheros que están en la misma carpeta que nuestra página principal.
---
## Manual de Usuario
### Requerimientos

1. Es necesario tener instalado [**node.js**](https://nodejs.org/es/download) y cualquier API, por ejemplo [**Visual Studio Code**](https://code.visualstudio.com/download).
2. En este proyecto se ha trabajado con la versión v22.14.0. Para ver la versión de **node.js** se ejecuta en la terminal el siguiente comando: ```node -v```
3. Una vez instaladas estas dos herramientas, es necesario tener acceso a los ficheros del proyecto. Se pueden obtener de dos formas:
   1. Descargando la carpeta [_Public_](https://github.com/dsanta2021/LTAW-Practicas/tree/main/P1/public) dentro de la carpeta **P1** y, además, el fichero [**tienda.js**](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P1/tienda.js).
   2. Clonando este [repositorio](https://github.com/dsanta2021/LTAW-Practicas). Dentro de él se usarían los ficheros dentro de la carpeta **P1** como son **tienda.js** y todos los que hay en la carpeta _Public_.

### ¿Cómo hacer funcionar el proyecto?
Hay dos formas de _ejecutar_ el **servidor web** para poder acceder a la tienda online:

1. Desde la línea de comandos:
   1. **Abre una terminal** y accede a hasta la **carpeta P1**.
   2. Ejecuta la siguiente instrucción:
      ```
      node tienda.js
      ```
      Al ejecutarlo debería de salir lo siguiente:

         ![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P1/wiki/ejecucion_terminal.png?raw=true)

   3. Ahora, de nuevo, hay dos opciones:
      1. **Pinchar sobre la _URL_** que ha aparecido en la terminal.
      2. **Abre el navegador** de tu preferencia y **escribe** lo siguiente: ```https://localhost:8001/```

   Con estos tres simples pasos, se debería de ver desde el navegador la **página principal de la FrikiShop**:

      ![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P1/wiki/pagina_principal_tienda.png?raw=true)

2. Desde **Visual Studio Code**:
   1. **Abre Visual Studio Code** y accede a la **carpeta P1**.
   2. Abre el fichero **tienda.js** y **ejecútalo** como se ve en la siguiente imagen (botón resaltado en _verde_):
      ![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P1/wiki/ejecucion_vsc.png?raw=true)

      Al darle al botón **_Run and Debug_** se abrirá la terminal de Visual Studio Code:
         ![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P1/wiki/ejecucion_vsc_2.png?raw=true)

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

Este proyecto consiste en el desarrollo de una **tienda online** friki (**FrikiShop**) utilizando **Node.js**, concretamente su **versión** _v22.14.0_. El **servidor** es capaz de manejar **solicitudes HTTP**, **servir archivos estáticos** (_HTML_, _CSS_, _JavaScript_ e _imágenes_) y generar una **página de error** personalizada en caso de que un recurso no esté disponible o un producto no esté disponible.

### Organización del Proyecto
```
P1/                              # Carpeta de la Práctica 1
├── tienda.js                    # Servidor web en Node.js
├── public/                      # Archivos estáticos
│   │── index.html               # Página principal de la tienda
│   │── producto1.html           # Página del producto 1
│   │── producto2.html           # Página del producto 2
│   │── producto3.html           # Página del producto 3
│   │── producto4.html           # Página del producto 4
│   │── producto5.html           # Página del producto 5
│   │── producto6.html           # Página del producto 6
│   │── producto7.html           # Página del producto 7
│   │── producto8.html           # Página del producto 8
│   │── producto9.html           # Página del producto 9
│   │── css/                     # Carpeta de hojas de estilo
│   │   │── styless.css          # CSS de la página principal
│   │   │── styless_products     # CSS de las páginas de los productos
│   │   └── styles_error.css     # CSS de las páginas de error
│   │── img/                     # Carpeta de imágenes
│   └── js/                      # Carpeta de scripts JavaScript
│       └── scripts.js           # Código JavaScript que da funcionalidades a las páginas
```
El proyecto está estructurado en varias carpetas y archivos para mantener una organización clara y facilitar el mantenimiento. Ya que permite separar de manera eficiente la lógica del servidor, los archivos HTML, los estilos, los scripts y los recursos multimedia.

#### 🖥️ **Raíz del proyecto (`P1/`)**  
- En ella está**`tienda.js`**, servidor web en **Node.js** que gestiona las solicitudes y sirve los archivos estáticos.  

#### 🌐 **Carpeta `public/`** (Archivos estáticos)  
Contiene todos los archivos que el servidor debe servir a los clientes.  

##### 📄 **HTML**  
- **`index.html`**: **Página principal** de la tienda.  
- **`productoX.html`**: **Páginas** individuales para cada **producto**.  

##### 🎨 **CSS (`public/css/`)**  
- **`styless.css`**: Estilos generales de la tienda.  
- **`styless_products.css`**: Estilos específicos para las páginas de productos.  
- **`styles_error.css`**: Estilos para las páginas de error.  

##### 🖼️ **Imágenes (`public/img/`)**  
Carpeta donde se almacenan las imágenes de los productos y otros elementos gráficos.  

##### 📝 **JavaScript (`public/js/`)**  
- **`scripts.js`**: Contiene las funcionalidades dinámicas de la tienda, como el buscador de productos.  

---
### Servidor Web
El **servidor web** está desarrollado en **Node.js**, concretamente con su **versión** _v22.14.0_, para la **FrikiShop**. El **servidor** se encarga de **servir archivos estáticos** (_HTML_, _CSS_, _JavaScript_ e _imágenes_) y generar una **página de error** en caso de que un recurso no esté disponible o un producto no esté disponible. El **servidor**, por **especificaciones**, escuchará en el **puerto ** `8001` y permitirá **acceder** a los archivos estáticos de la tienda que hay en la la carpeta `public`. El **servidor** se implementa en el archivo `tienda.js`, utilizando los **módulos** `http`, `fs` y  `path`.

#### Importación de módulos
```javascript
const fs = require('fs');
const http = require('http');
const path = require('path');
const { URL } = require('url');
```
Estos **módulos** permiten:
- `fs`: Leer archivos del sistema.
- `http`: Crear el servidor.
- `path`: Manejo de rutas de archivos.
- `url`: Trabajar con URLs.

#### Definición de constantes
```javascript
const PUERTO = 8001;
const PUBLIC_DIR = path.join(__dirname, 'public');
const RUTAS = {
    index: path.join(PUBLIC_DIR, 'index.html'),
    error: path.join(PUBLIC_DIR, 'error.html'),
    img: path.join(PUBLIC_DIR, 'img'),
    css: path.join(PUBLIC_DIR, 'css'),
    js: path.join(PUBLIC_DIR, 'js')
};
```
Estas **constantes** definen:
- `PUERTO`: Puerto donde el servidor escuchará las peticiones (Especificaciones).
- `PUBLIC_DIR`: Directorio donde se almacenan los archivos públicos.
- `RUTAS`: Rutas predefinidas para archivos estáticos.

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

Se define una función que maneja la **lectura** y **envío** de archivos.
```javascript
function servirArchivo(res, rutaArchivo) {
    const ext = path.extname(rutaArchivo).toLowerCase();
    const contentType = mimeTypes[ext];

    fs.readFile(rutaArchivo, (err, data) => {
        if (err) {
            console.error(`Error al leer el archivo: ${rutaArchivo}`);
            fs.readFile(RUTAS.error, (err, data) => {
                if (err) {
                    res.writeHead(404, { 'Content-Type': 'text/html' });
                    res.end('<h1>Error 404 - Not Found</h1>');
                } else {
                    res.writeHead(404, { 'Content-Type': 'text/html' });
                    res.end(data);
                }
            });
        } else {
            res.writeHead(200, { 'Content-Type': contentType });
            res.end(data);
        }
    });
}
```
- Si el archivo **existe**, se envía con el `Content-Type` adecuado.
- Si **no existe**, se devuelve la página de error.

#### Creación del Servidor

Se define el **servidor _HTTP_** y se maneja cada petición.
```javascript
const server = http.createServer((req, res) => {
    const url = new URL(req.url, `http://${req.headers.host}`);
    const extension = path.extname(url.pathname);
    let filePath = path.join(PUBLIC_DIR, url.pathname);

    switch (url.pathname) {
        case '/':
            console.log("Petición: Página principal");
            filePath = RUTAS.index;
            break;

        case '/error.html':
            console.log("Petición: Página de error");
            filePath = RUTAS.error;
            break;
    }
```

- Si la petición es `/`, se sirve `index.html`.
- Si la petición es `/error.html`, se sirve `error.html`.

```javascript
    switch (extension) {
        case '.html':
            path.join(PUBLIC_DIR, path.basename(url.pathname));
            break;

        case '.css':
            filePath = path.join(RUTAS.css, path.basename(url.pathname));
            break;

        case '.js':
            filePath = path.join(RUTAS.js, path.basename(url.pathname));
            break;

        case '.jpg':
        case '.jpeg':
        case '.png':
        case '.gif':
        case '.ico':
            filePath = path.join(RUTAS.img, path.basename(url.pathname));
            break;

        default:
            console.log("Petición: Página de error");
            filePath = RUTAS.error;
            break;
    }
```

- Se determina el tipo de archivo y se busca en el directorio adecuado. De esta forma que para cada petición se sirva el archivo adecuado.

#### Iniciar el Servidor

Finalmente, se **inicia** el servidor en el **puerto _8001_**.
```javascript
server.listen(PUERTO, () => {
    console.log(`🚀 Servidor en marcha en http://localhost:${PUERTO}`);
});
```
Acceder a `http://localhost:8001` según como se ha explicado en [Manual de Usuario](#Manual-de-Usuario).

---
### Front-end
El **front-end** de la tienda en línea **_**FrikiShop**_** está compuesto por:
- **HTML5** para la estructura.
- **CSS3** con flexbox y grid para el diseño.
- **JavaScript** para la interactividad.

Más concretamente por:
- **index.html**: **Página principal** que muestra los productos disponibles.
- **styles.css**: Archivo _CSS_ principal para los **estilos generales**.
- **script.js**: Archivo JavaScript que proporciona **interactividad** a la página.
- **Productos individuales**: Cada producto tiene su propia página con la misma estructura y estilos compartidos.
  - `productoX.html` (donde X representa un número identificador del producto).
  - `styles_products.css`: Archivo _CSS_ específico para las **páginas de producto**.
  - `script.js`: Se reutiliza el mismo script general.
- **Páginas de error**: Se incluyen **dos** páginas de **error**.
  - `error.html`: Para rutas inexistentes.
  - `producto_no_encontrado.html`: Para productos **no disponibles** o no encontrados.
  - `styles_error.css`: Archivo CSS para los **estilos de errores**.
  - `script.js`: Se reutiliza el script general.

#### Página Principal
Archivo **HTML** principal (_index.html_) que contiene:
- Una **barra superior** con el _logo_, un _buscador_ y _accesos rápidos_.
- Una **barra de navegación** con opciones como "_Ofertas_" y "_Novedades_".
- Una **sección de productos**, donde cada producto se presenta con su _imagen_, _título_, _descripción_ y _enlace_ a su página individual.

El estilo que define el diseño general de la página está en _styless.css_:
- **Fuente principal** estilo arcade-neón.
- **Colores predominantes**: tonos oscuros con neón.
- **Diseño responsive** con `grid` y `flexbox` para la organización de elementos.
- **Efectos visuales**.
- **Responsive**. **Compatible** con otros tamaños de **pantallas**.

Además, tiene **elementos interactivos** gracias a `script.js`. Este se explica con mayor detalle más [adelante](#scriptjs), pero en resumen proporciona:
- Implementa **funcionalidad del buscador**.
- Gestiona **eventos de botones**.
- Permite **cambios dinámicos** en la interfaz según la interacción del usuario.

#### Páginas de Productos

![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P1/wiki/pagina_producto.png?raw=true)

Cada página de **producto** (productoX.html) incluye:
- **Detalles del producto**: _Nombre_, _descripción_, _precio_, _botón de compra_  y _botón de inicio.
- **Galería de imágenes** con distintas vistas del producto gracias a la galería de imágenes.
- **Estilos específicos** aplicados mediante _styles_products.css_.
- **Interactividad** gracias a `script.js`.
- **Responsive**. **Compatible** con otros **dispositivos**.

#### Páginas de error (error.html y producto_no_encontrado.html)

| ![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P1/wiki/pagina_error.png?raw=true) | ![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P1/wiki/pagina_producto_no_encontrado.png?raw=true) |
|----------------------------------|----------------------------------|

- **Mensaje de error** con **imagen** y _opción_ para volver a la _página principal_.
- **Estilos diferenciados** para destacar el error.
- **Interactividad** gracias a `script.js`.
- **Responsive**. **Compatible** con otros tamaños de **pantallas**.

#### script.js
El archivo `script.js` proporciona **interactividad** a la tienda **_FrikiShop_**, gestionando eventos en la interfaz y mejorando la experiencia del usuario mediante las siguientes **funciones**:

- Redirección desde el logo y botón de inicio**  
Cuando el usuario hace clic en el logo o en el botón de inicio, la página se redirige a la página principal (`index.html`).  
```js
document.querySelector(".logo").addEventListener("click", () => window.location.href = "/");
document.querySelector(".acciones a[href='#']").addEventListener("click", () => window.location.href = "/");
```
- Se capturan los **clics** en el _logo_, _nombre_ y en el _botón de inicio_.
- Se usa `window.location.href` para redirigir al usuario a la página principal.

- **Funcionalidad del buscador**:
El buscador permite a los usuarios ingresar un término de **búsqueda** y ser redirigidos a `index.html` con el término como parámetro en la URL.  
```js
const searchInput = document.querySelector(".buscador input");
const searchButton = document.querySelector(".buscador button");

const realizarBusqueda = () => {
    const searchTerm = searchInput.value.trim().toLowerCase();
    if (searchTerm) {
        window.location.href = `index.html?search=${encodeURIComponent(searchTerm)}`;
    }
};

searchButton.addEventListener("click", realizarBusqueda);
searchInput.addEventListener("keydown", (event) => {
    if (event.key === "Enter") {
        realizarBusqueda();
    }
});
```
- Se **capturan** el _campo_ de entrada del buscador (`input`) y el _botón de búsqueda_.
- `realizarBusqueda()` obtiene el texto ingresado, lo _convierte a minúsculas_ y _redirige_ a `index.html` con el término como parámetro en la **URL**(`?search=termino`).
- Se activa con **dos** eventos:
  - **Clic** en el **botón** de búsqueda.
  - **Presionar** "Enter" en el campo de búsqueda.

Cuando la página carga, si hay un parámetro de búsqueda en la **URL**, se **filtran** los productos mostrados.  

```js
const params = new URLSearchParams(window.location.search);
const searchTerm = params.get("search");

if (searchTerm) {
    const productos = document.querySelectorAll(".producto");
    let found = false;

    productos.forEach(producto => {
        const nombre = producto.querySelector("h2").textContent.toLowerCase();
        if (nombre.includes(searchTerm)) {
            producto.style.display = "block";
            found = true;
        } else {
            producto.style.display = "none";
        }
    });

    if (!found) {
        window.location.href = "producto_no_encontrado.html";
    }
}
```
- Se extrae el **parámetro** `search` de la **URL** usando `URLSearchParams`.
- Se recorren todos los **productos** (`.producto`) para verificar si el nombre coincide con la búsqueda.
- Si el producto coincide, se _muestra_ (`display: block`); si no, se _oculta_ (`display: none`).
- Si **no se encuentra** ningún producto, el usuario es redirigido a `producto_no_encontrado.html`.
- Un **ejemplo** sería escribir `funko`. De está forma se **mostrarían** los tres productos que son Funko Pop!, como se ve en la siguiente imagen.

![](https://github.com/dsanta2021/LTAW-Practicas/blob/main/P1/wiki/ejemplo_busqueda.png?raw=true)

---
## Mejoras
### 📂 Organización del proyecto en carpetas  
Se ha [**estructurado**](#organización-del-proyecto) el proyecto en distintas **carpetas** para mejorar la organización y facilitar la gestión de archivos.  

### 🎨 Logo y favicon  
Se ha añadido un **logo** en la barra superior y un **favicon** para darle identidad visual a la tienda.  

### 🛍️ 9 productos  
La tienda cuenta con un **catálogo de 9 productos** con imágenes, descripciones y precios.  

### 💅 CSS mejorado  
Se ha optimizado el diseño con **estilos** más atractivos, efectos de sombra y animaciones sutiles para mejorar la experiencia del usuario.  

### 🖼️ Galerías de imágenes con CSS  
Cada producto tiene una **galería de imágenes** interactiva, permitiendo resaltar imágenes al pasar el cursor sobre ellas.  

### 📱 Implementación para otros dispositivos (responsive)  
Se ha adaptado toda la tienda para que sea completamente **responsive** y se vea bien en distintos tamaños de pantalla, desde ordenadores hasta **móviles**.  

### ⚠️ Páginas de error personalizadas  
Se han diseñado dos páginas de error:  
- **Error 404**: Para cuando un usuario intenta acceder a una página inexistente.  
- **Producto no encontrado**: Para cuando se busca un producto que no está disponible en la tienda.  

### 🔗 Navegación en "Inicio" y logo  
Al hacer clic en "_Inicio_" o en el `logo`, el usuario será **redirigido** a la página principal de la tienda. [Ver](#scriptjs)

### 🔍 Buscador de productos  
Se ha implementado un [**buscador**](#scriptjs) que permite filtrar productos en tiempo real según el texto ingresado, mostrando los resultados de manera dinámica.  

### 📂 Servidor web con soporte para archivos .gif y .ico  
El servidor es capaz de servir archivos estáticos en distintos formatos, incluyendo imágenes GIF y archivos de icono ICO.  

---
### Ideas para Mejoras futuras:
  - [ ] Selector de idioma: Permitirá cambiar entre español e inglés cambiando el archivo HTML (Será para la próxima práctica).
  - [ ] Contacto: Se enlazará a una página de contacto.
  - [ ] Carrito: Crear una página base del carrito.
  - [ ] Menú desplegable
  - [ ] Ofertas: Filtrará los productos en oferta.
  - [ ] Últimas novedades: Mostrará solo los productos marcados como nuevos.

---
## Licencia
[![](https://raw.githubusercontent.com/dsanta2021/LTAW-Practicas/c350bc1d51084cee6a1cf4d64beeffb8600e0e4b/P0/P0-2/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en)