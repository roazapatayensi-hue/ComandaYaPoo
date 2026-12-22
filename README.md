# Comanda Ya

Aplicación web sencilla creada para practicar fundamentos de JavaScript y, posteriormente, la programación orientada a objetos (POO).

## Descripción

**Comanda Ya** presenta la interfaz básica de un sistema para registrar platos de un restaurante. Permite seleccionar el tipo de plato, ingresar el nombre y el precio, y enviar el formulario para mostrar una confirmación visual.

Actualmente, el proyecto contiene una estructura inicial de interfaz. El JavaScript confirma el envío del formulario mediante una notificación temporal; aún no guarda ni muestra los platos en la sección **Menú**.

## Funcionalidades actuales

- Interfaz adaptable para registrar un plato.
- Selección entre hamburguesa, pizza y bebida.
- Campos para el nombre y el precio del plato.
- Validación nativa de campos obligatorios.
- Mensaje de confirmación al enviar el formulario.
- Estilos con una paleta temática de restaurante y soporte para reducir animaciones.

## Tecnologías

- HTML5
- CSS3
- JavaScript

No utiliza frameworks, gestores de paquetes ni servidores de desarrollo.

## Estructura del proyecto

```text
ComandaYaPoo/
├── index.html
├── css/
│   └── estilos.css
├── js/
│   └── 0-base.js
├── LICENSE
└── README.md
```

### Archivos principales

- `index.html`: define la estructura de la página y el formulario.
- `css/estilos.css`: contiene el diseño visual, el formulario, las tarjetas y las animaciones.
- `js/0-base.js`: controla el evento de envío del formulario y la notificación.

## Cómo ejecutar el proyecto

No requiere instalación. Desde el sistema operativo:

1. Descarga o clona el repositorio.
2. Abre la carpeta del proyecto.
3. Ejecuta `index.html` directamente en el navegador.

También puedes iniciar un servidor local desde la terminal:

```powershell
cd C:\Users\camil\Desktop\ComandaYaPoo
py -m http.server 5500
```

Después, visita `http://localhost:5500` en el navegador.

## Uso

1. Selecciona el tipo de plato.
2. Escribe el nombre.
3. Introduce el precio.
4. Pulsa **Agregar al Menú**.
5. Observa el mensaje **Formulario enviado correctamente**.

## Próximas mejoras

La implementación puede ampliarse para:

- Crear clases para representar platos y comandas.
- Agregar los platos registrados al contenedor **Menú**.
- Editar y eliminar platos.
- Calcular el total de una comanda.
- Guardar la información en `localStorage`.
- Mostrar el detalle de pedidos y el total de ventas.

## Autor

Yensi Roa Zapata

## Licencia

Este proyecto está publicado bajo la licencia MIT. Consulta el archivo [LICENSE](LICENSE) para más información.
