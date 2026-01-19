# MANUAL DE USUARIO: BAR APP INTERFACE
**Módulo: Desarrollo de Interfaces**

---

## 📄 1: Portada

**Proyecto:** Bar App Interface
**Entorno:** Ciclo Superior DAM Dual  

**Versión:** 1.0  
**Fecha:** Enero de 2026  
**Desarrollado por:** Fernando Parga Fernández  

---

## 📇 2: Índice

1.  [Introducción](#introducción)
2.  [Explicación Detallada de la Aplicación](#explicación-detallada-de-la-aplicación)
    * [Panel de Control y Monitorización](#1-panel-de-control-y-monitorización)
    * [Flujo de Creación de Comandas](#2-flujo-de-creación-de-comandas)
    * [Lógica de Selección y Catálogo](#3-lógica-de-selección-y-catálogo)
    * [Seguridad en el Borrado y Cierre](#4-seguridad-en-el-borrado-y-cierre)
3.  [Preguntas Frecuentes (FAQ)](#preguntas-frecuentes-faq)
4.  [Contacto y Soporte](#contacto-y-soporte)

---

## 🖥️ 3: Explicación Detallada de la Aplicación

### Introducción
**Bar App Interface** es una solución profesional desarrollada con el framework Flutter, diseñada específicamente para optimizar la toma de pedidos en entornos de hostelería de alto ritmo. La arquitectura se basa en el patrón **MVVM (Model-View-ViewModel)**, lo que garantiza que la interfaz responda instantáneamente a cualquier cambio en los datos de las comandas.

### 1. Panel de Control y Monitorización
Al iniciar la sesión, el usuario accede a la **Pantalla Principal (Home)**. Este panel permite al personal del bar tener una visión global del estado de las mesas en tiempo real.

* **Tarjetas Dinámicas:** Cada mesa abierta se visualiza en una tarjeta (`Card`) que resume la información crítica: nombre de la mesa e importe total.
* **Gestión de Espacio:** Gracias al uso de `ExpansionTile`, la interfaz se mantiene limpia. El usuario puede expandir una mesa específica para revisar los productos sin perder de vista el resto de las comandas activas.
* **Estilos Visuales:** Se ha optado por una paleta de colores basada en **Teal** y **Indigo**, que reduce la fatiga visual durante turnos largos y resalta los precios en negrita para evitar confusiones en el cobro.



### 2. Flujo de Creación de Comandas
El proceso para dar de alta una nueva mesa se ha diseñado para ser a prueba de errores, minimizando los pasos necesarios:

* **Acceso Rápido:** Mediante el `FloatingActionButton` azul, el camarero abre el formulario de creación.
* **Identificación Obligatoria:** La aplicación incluye un motor de **validación de formularios**. Si el usuario intenta guardar una mesa sin nombre, el campo de texto activará un aviso de error visual. Esto asegura que no existan "pedidos huérfanos" en el sistema.
* **Interfaz de Edición:** La pantalla permite cambiar el nombre de la mesa en cualquier momento, sincronizando el cambio automáticamente con el ViewModel gracias a los `listeners`.


### 3. Lógica de Selección y Catálogo
La selección de productos es la parte más interactiva de la herramienta. Al pulsar "Seleccionar Productos", el sistema despliega la carta digital:

* **Navegación en Cuadrícula:** El catálogo se organiza en un `GridView` optimizado de 6 columnas. Esto permite que el camarero localice productos icónicos como la *Estrella Galicia* o la *Tarta de Queso* de forma visual y rápida.
* **Feedback mediante Tooltips:** Se han implementado **Tooltips** en todos los botones de control de cantidad. Al mantener pulsado el icono de añadir o quitar, el sistema muestra una etiqueta de texto descriptiva. Esta característica es vital para la formación de nuevo personal.
* **Snackbars de Confirmación:** Cada vez que se modifica la selección, la aplicación lanza un `SnackBar` informativo. Estos mensajes son breves y no bloquean la pantalla, permitiendo seguir trabajando mientras se recibe confirmación de que el sistema ha procesado el cambio.


### 4. Seguridad en el Borrado y Cierre
Dada la importancia de los datos económicos en un negocio, se han integrado barreras de seguridad para evitar la pérdida accidental de información:

* **Diálogos de Confirmación:** Antes de eliminar un pedido o cerrar una mesa, la aplicación interrumpe el flujo con un `AlertDialog`. El usuario debe confirmar explícitamente la acción de **"ELIMINAR"**. 
* **Validación de Guardado:** El botón de confirmación final solo se habilita cuando el pedido es "válido" (nombre de mesa presente y al menos un producto seleccionado). Si el pedido no cumple estos requisitos, el sistema muestra un Tooltip explicando por qué no se puede guardar.
* **Resumen Final de Cobro:** Antes de cerrar, el usuario puede acceder a una vista de **Resumen Final**. Esta pantalla está diseñada para ser mostrada al cliente, con un desglose claro de productos, cantidades y un total resaltado en color verde esperanza, facilitando la transparencia en el servicio.

---

## ❓ 4: Preguntas Frecuentes (FAQ)

**1. ¿Qué sucede si cierro la aplicación sin guardar un pedido nuevo?** La aplicación está diseñada para ser reactiva. Sin embargo, si no confirmas la creación de la mesa, los datos temporales se descartarán para evitar saturar la lista de pedidos con pruebas fallidas.

**2. ¿Puedo editar una mesa que ya está abierta?** Sí. Simplemente pulsa en el icono del **lápiz (editar)** en la pantalla principal. Podrás añadir más productos o corregir el nombre de la mesa sin necesidad de borrar el pedido anterior.

**3. ¿Por qué algunos iconos muestran un texto al dejarlos pulsados?** Es la función de **Tooltips**. Está pensada para ayudarte a identificar la función de cada botón sin necesidad de leer manuales complejos, mejorando la curva de aprendizaje.

---

## ☎️ 5: Contacto y Soporte

Para incidencias técnicas, errores en la carga de imágenes o propuestas de nuevas funcionalidades en la interfaz:

* **Desarrollador Responsable:** Fernando Parga Fernández
* **Email:** 50nando05@gmail.com
* **GitHub:** [GitHub - Nando5P](https://github.com/Nando5P)
* **Proyecto Educativo:** Desarrollo de Interfaces - 2º DAM Dual.

---