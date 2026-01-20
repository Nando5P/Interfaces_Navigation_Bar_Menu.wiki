# ❓ Preguntas Frecuentes (FAQ)

En esta sección resolvemos las dudas más comunes que pueden surgir al utilizar la aplicación **Bar App Interface**.

---

### 1. ¿Por qué algunos productos no muestran su fotografía?
La aplicación está preparada para gestionar errores de carga de archivos. Si una imagen no se encuentra en la ruta establecida (`assets/images/`), el sistema mostrará automáticamente un **avatar circular con la letra inicial del producto** sobre un fondo de color. Esto garantiza que la interfaz siga siendo funcional y estética aunque falte un recurso visual.

### 2. ¿Es posible añadir cantidades negativas a un pedido?
**No.** La lógica de negocio implementada en el ViewModel impide que existan valores menores a cero. Si pulsas el botón de "quitar" cuando la cantidad es 1, el producto se eliminará automáticamente de la lista de selección. El sistema "clampa" los valores para asegurar que la contabilidad del bar sea siempre correcta.

### 3. ¿Cómo puedo saber qué hace cada icono de la pantalla?
Hemos integrado un sistema de **ayuda contextual mediante Tooltips**. Si tienes dudas sobre la función de un botón (como el de "Cerrar mesa" o "Imprimir"), simplemente mantén pulsado el icono durante un segundo. Aparecerá una pequeña etiqueta flotante con una descripción breve de su utilidad.

### 4. ¿Qué ocurre si salgo de la pantalla de "Nuevo Pedido" sin guardar?
Si pulsas el botón "Cancelar" o retrocedes con el botón físico del móvil sin haber pulsado "Guardar Pedido", los datos introducidos se descartarán. Esto es una medida de seguridad para evitar que la base de datos se llene de pedidos de prueba o errores accidentales.

### 5. ¿Puedo cambiar el nombre de una mesa una vez abierta?
**Sí.** En la pantalla principal, localiza el pedido que quieras modificar y pulsa el icono del **lápiz azul (Editar)**. Accederás de nuevo al formulario donde podrás corregir el nombre de la mesa o añadir/quitar productos. Al darle a "Guardar", los cambios se actualizarán en el panel principal.

### 6. ¿La aplicación guarda los datos al cerrarla completamente?
Para esta versión de la práctica, los datos se gestionan en la memoria volátil del dispositivo (estado de la aplicación). Si cierras la aplicación por completo (matas el proceso), la lista de pedidos se reiniciará con los datos de ejemplo predefinidos.

---

[🏠 Volver al Índice](https://github.com/Nando5P/Interfaces_Navigation_Bar_Menu/wiki) | [⬅️ Volver a Explicación](https://github.com/Nando5P/Interfaces_Navigation_Bar_Menu/wiki/Manual-de-Usuario) | [Ir a Contacto ➡️](manual-contacto)