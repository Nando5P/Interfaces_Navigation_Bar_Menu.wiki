# MANUAL DE USUARIO - BAR APP INTERFACE
**Módulo: Desarrollo de Interfaces**

---

## 📄 1: Portada

**Proyecto:** Aplicación de Gestión de Comandas (Bar App)  
**Entorno:** Ciclo Superior DAM Dual  

**Versión:** 1.0  
**Fecha:** Enero de 2026  
**Desarrollado por:** Fernando Parga Fernández  
**Contacto:** 50nando05@gmail.com  

---

## 📇 2: Índice

1.  [Introducción](#introducción)
2.  [Acciones Principales](#acciones-principales)
    * [Gestión de Pedidos Activos](#1-gestión-de-pedidos-activos)
    * [Creación de un Nuevo Pedido](#2-creación-de-un-nuevo-pedido)
    * [Selección de Productos (Carta)](#3-selección-de-productos-carta)
    * [Finalización y Feedback](#4-finalización-y-feedback)
3.  [Preguntas Frecuentes (FAQ)](#preguntas-frecuentes-faq)
4.  [Contacto y Soporte](#contacto-y-soporte)

---

## 🖥️ 3: Explicación de la Aplicación (I)

### Introducción
**Bar App Interface** es una herramienta diseñada para facilitar la toma de comandas en bares y restaurantes. La aplicación utiliza un patrón MVVM para asegurar que los datos de tus pedidos estén siempre actualizados y sea fácil navegar entre las mesas.

### 1. Gestión de Pedidos Activos
La pantalla de inicio (Home) muestra todas las mesas que tienen una cuenta abierta.
* **Visualización rápida:** Cada tarjeta indica el nombre de la mesa y el número de productos.
* **Despliegue de detalles:** Al pulsar en la tarjeta, verás la lista completa de ítems (ej: 3x Cafés, 1x Tarta de Queso).
* **Edición:** Si el cliente desea añadir algo más, el icono del **lápiz** permite reabrir la comanda.
* **Borrado Seguro:** El icono de la **papelera** permite cerrar la cuenta. *Nota: Se ha incluido un diálogo de confirmación (validación) para evitar que borres un pedido por error.*

---

## 🖥️ 4: Explicación de la Aplicación (II)

### 2. Creación de un Nuevo Pedido
Para empezar una comanda, pulsa el botón flotante **"Nuevo Pedido"**.
* **Validación de Datos:** Es obligatorio poner un nombre o mesa. Si intentas avanzar sin nombre, el sistema te mostrará un mensaje de error en el campo de texto.

### 3. Selección de Productos (Carta)
Al entrar en "Seleccionar Productos", verás una cuadrícula con la oferta del bar (Estrella Galicia, Tortilla, etc.).
* **Tooltips:** Si dejas pulsado el dedo sobre los botones `+` o `-`, aparecerá un globo de texto informativo que te indica para qué sirve el botón.
* **Control de Cantidad:** El sistema no permite números negativos. Si restas cuando hay 0, el producto simplemente se descarta.

### 4. Finalización y Feedback
Al terminar de configurar el pedido, puedes ir a "Ver Resumen Final".
* **Snackbar de éxito:** Al pulsar "Finalizar", aparecerá un mensaje en la parte inferior (Snackbar) confirmando que el pedido se ha procesado correctamente.

---

## ❓ 5: Preguntas Frecuentes (FAQ)

**1. ¿Por qué no se activa el botón de "Guardar"?** Asegúrate de haber introducido el nombre de la mesa y de haber seleccionado al menos un producto en la carta.

**2. ¿Cómo sé si un pedido se ha guardado bien?** La aplicación te mostrará un aviso verde (Snackbar) en la parte inferior de la pantalla cada vez que realices una acción con éxito.

**3. ¿Qué significan los iconos?** Si tienes dudas sobre un icono, mantén pulsado el botón. Hemos implementado ayuda visual (Tooltips) en toda la interfaz para guiarte.

**4. ¿Puedo recuperar un pedido borrado?** No. Por seguridad de los datos, una vez que confirmas la eliminación en el diálogo emergente, la comanda se borra definitivamente.

---

## ☎️ 6: Contacto y Soporte

Si tienes problemas técnicos con la interfaz o necesitas reportar un fallo en la lógica de navegación:

* **Responsable:** Fernando Parga Fernández
* **Email:** 50nando05@gmail.com
* **GitHub Oficial:** [Nando5P](https://github.com/Nando5P)

---