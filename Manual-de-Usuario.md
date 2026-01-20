# 🖥️ Guía Detallada: Funcionamiento y Lógica de la App

Esta sección ofrece una explicación profunda sobre el diseño, la arquitectura y el flujo operativo de la aplicación **Bar App Interface**. Se ha diseñado bajo el patrón **MVVM (Model-View-ViewModel)** para garantizar una experiencia de usuario fluida y profesional.

---

## 1. Panel de Control y Monitorización de Pedidos

Al iniciar la aplicación, el usuario accede a la **Pantalla Principal (Home)**. Esta vista es el centro neurálgico del bar, permitiendo una monitorización constante del estado de las mesas.

### Visualización mediante Tarjetas Inteligentes
Cada mesa abierta se representa mediante una `Card` de Material Design. La interfaz ha sido optimizada para mostrar la información crítica de un solo vistazo:
* **Identificador de Mesa:** Nombre o número asignado.
* **Resumen Económico:** Importe total acumulado hasta el momento, resaltado en negrita y color Teal.
* **Estado de la Comanda:** Número de ítems registrados.

### Sistema de Despliegue Dinámico
Para evitar la saturación de la pantalla, se ha implementado el componente `ExpansionTile`. Esto permite que el camarero, sin cambiar de ventana, pueda desplegar el detalle de una mesa específica para revisar qué ha pedido el cliente (ej: *2x Caña*, *1x Tapa Bravas*). Al volver a pulsar, la tarjeta se contrae, manteniendo el panel organizado.

---

## 2. Flujo de Creación de una Nueva Comanda

El proceso de registro de pedidos se ha diseñado siguiendo estrictos criterios de **usabilidad (UX)** para minimizar errores durante el servicio.

### Paso 1: Identificación y Validación de Seguridad
Al pulsar el botón flotante **"+"**, el sistema requiere un nombre o número de mesa. Se ha integrado un **motor de validación de formularios** que actúa de la siguiente manera:
* **Validación visual:** Si se intenta avanzar sin nombre, el campo de texto se marca en rojo y lanza un aviso: *"Este campo es obligatorio"*.
* **Bloqueo de seguridad:** El botón de "Guardar Pedido" permanece deshabilitado hasta que el formulario sea válido, evitando la creación de registros vacíos en la base de datos.

### Paso 2: Selección desde la Carta Digital
Al pulsar en "Seleccionar Productos", se abre el catálogo visual del bar. 
* **Interfaz GridView:** Los productos se organizan en una cuadrícula de 6 columnas. Esto permite una localización visual rápida de iconos como la *Estrella Galicia* o el *Bocadillo de Calamares*.
* **Gestión de Errores en Imágenes:** Si una imagen de producto falla al cargar, el sistema muestra automáticamente un avatar con la inicial del producto, asegurando que la estética de la app nunca se rompa.

---

## 3. Lógica de Interacción y Feedback (UX)

Para que la aplicación sea intuitiva incluso para personal sin formación previa, se han incluido elementos de ayuda visual constante:

### Ayuda Mediante Tooltips
Siguiendo las mejores prácticas de accesibilidad, hemos añadido **Tooltips** en todos los botones críticos (añadir, quitar, borrar, imprimir). Si el usuario mantiene pulsado un botón, aparecerá un globo de texto descriptivo (ej: *"Añadir unidad"* o *"Revisar desglose final"*).

### Notificaciones Reactivas (Snackbars)
La aplicación se comunica constantemente con el usuario mediante **Snackbars**:
* **Confirmación de Selección:** Al volver de la carta, aparece un aviso indicando *"Lista de productos actualizada"*.
* **Avisos de Guardado:** Al confirmar una comanda, un Snackbar verde confirma: *"Pedido guardado con éxito"*.
* **Gestión de Borrado:** Al eliminar un producto, el sistema informa exactamente de qué producto se ha quitado de la lista.

---

## 4. Finalización y Seguridad de Datos

### Resumen Final de Cobro
Antes de cerrar el proceso, la pantalla de **Resumen Final** ofrece una vista estilo "ticket". Es una pantalla limpia, con el logotipo del bar de fondo (con opacidad reducida) y un desglose claro de precios y cantidades, ideal para mostrar al cliente antes del pago.

### Diálogos de Confirmación (Prevención de Desastres)
Para evitar que un camarero borre una mesa activa por accidente, el borrado no es directo. Al pulsar el icono de la papelera, la aplicación lanza un `AlertDialog` de confirmación. El usuario debe elegir voluntariamente entre *"CANCELAR"* o *"ELIMINAR"*, asegurando que cada cierre de mesa sea una acción consciente.

---

[🏠 Volver al Índice](https://github.com/Nando5P/Interfaces_Navigation_Bar_Menu/wiki) | [Ir a FAQ ➡️](https://github.com/Nando5P/Interfaces_Navigation_Bar_Menu/wiki/FAQ)