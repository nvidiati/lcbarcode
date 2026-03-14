# 🏷️ Generador de Labels para Productos

![Preview](docs/screenshot.png)

\[![PHP](https://img.shields.io/badge/PHP-Backend-blue?logo=php)\]
\[![HTML2PDF](https://img.shields.io/badge/Library-html2pdf-green)\]
\[![Status](https://img.shields.io/badge/Status-Portfolio%20Project-orange)\]
\[![License](https://img.shields.io/badge/License-MIT-yellow)\]

Aplicación web desarrollada en **PHP** que utiliza la librería
**html2pdf** para generar **labels (etiquetas) imprimibles** destinadas
a productos de tiendas físicas.

El sistema permite generar etiquetas con **códigos de barras,
información del producto y precio**, listas para ser impresas y
colocadas en prendas de vestir o artículos exhibidos en tienda.

Los datos necesarios para generar cada etiqueta son enviados mediante
**parámetros GET**, lo que permite integrarlo fácilmente con otros
sistemas o scripts.

------------------------------------------------------------------------

# 📸 Vista previa

## Ejemplo de etiqueta generada

![Ejemplo etiqueta](docs/bc1.jpg)

## Otro estilo de etiqueta

![Segundo estilo](docs/bc2.jpg)

------------------------------------------------------------------------

# ✨ Características

-   🏷 Generación automática de **labels imprimibles**
-   📦 Incluye **códigos de barras**
-   💲 Muestra **precio del producto**
-   🧾 Generación de etiquetas en **PDF**
-   ⚡ Generación dinámica mediante **parámetros GET**
-   🖨 Optimizado para **impresión directa**
-   🛍 Ideal para **tiendas de ropa o retail**

------------------------------------------------------------------------

# 🛠 Tecnologías utilizadas

Este proyecto fue desarrollado utilizando:

-   **PHP**
-   **HTML**
-   **CSS**
-   **html2pdf (PHP library)**
-   **Barcode generation**

La librería **html2pdf** permite convertir HTML en documentos PDF listos
para imprimir.

------------------------------------------------------------------------

# ⚙️ Cómo funciona

1.  El sistema recibe los datos del producto mediante **parámetros
    GET**.
2.  Se genera una plantilla HTML con la información del producto.
3.  La librería **html2pdf** convierte el HTML en un **archivo PDF**.
4.  El resultado es una **etiqueta lista para imprimir**.

------------------------------------------------------------------------

# 📥 Ejemplo de uso

Un ejemplo de llamada al script podría ser:

    http://localhost/lcbarcode/?product=AVA%20Y%20VIV%20AVA&size=1X&price=999.99&barcode=7103946408107

Esto generará automáticamente la etiqueta con:

-   Nombre del producto
-   Talla
-   Precio
-   Código de barras

------------------------------------------------------------------------

# 🚀 Instalación

Clonar el repositorio:

``` bash
git clone https://github.com/nvidiati/lcbarcode.git
```

Mover el proyecto a tu servidor web:

    /var/www/html/lcbarcode

Abrir en el navegador:

    http://localhost/lcbarcode

Asegúrate de tener instaladas las dependencias necesarias para
**html2pdf**.

------------------------------------------------------------------------

# 📁 Estructura del proyecto

    lcbarcode
    │
    ├── index.php
    ├── html2pdf/
    ├── css/
    ├── docs/
    │   ├── screenshot.png
    │   ├── bc1.jpg
    │   └── bc2.jpg
    └── README.md

------------------------------------------------------------------------

# 💡 Posibles mejoras

Algunas mejoras que podrían implementarse:

-   Editor visual para diseñar etiquetas
-   Soporte para múltiples tamaños de label
-   Generación masiva de etiquetas
-   Exportación por lotes
-   Integración con sistemas de inventario

------------------------------------------------------------------------

# 📚 Casos de uso

Este sistema puede utilizarse en:

-   **Tiendas de ropa**
-   **Retail**
-   **Inventarios**
-   **Etiquetado de productos**
-   **Sistemas de punto de venta**

------------------------------------------------------------------------

# 👨‍💻 Autor

**Kris Bell**

GitHub\
https://github.com/nvidiati

------------------------------------------------------------------------

# 📄 Licencia

Este proyecto se distribuye bajo la licencia **MIT**.
