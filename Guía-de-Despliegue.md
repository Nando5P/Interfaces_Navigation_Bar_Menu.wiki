# 🚀 Guía de Despliegue - Bar App Interface

Esta guía detalla los pasos necesarios para configurar, instalar y ejecutar la aplicación de gestión de pedidos del bar en diferentes plataformas.

---

## 📋 1. Requisitos del Sistema

Para poder desplegar este proyecto, es necesario contar con el siguiente entorno configurado:

1.  **Flutter SDK**: Versión estable instalada. [Guía de instalación](https://docs.flutter.dev/get-started/install).
2.  **Dart SDK**: Incluido automáticamente con Flutter.
3.  **Git**: Para la gestión del código fuente.
4.  **IDE recomendado**: Visual Studio Code o Android Studio con los plugins de Flutter y Dart.

---

## 📥 2. Instalación y Configuración Inicial

Sigue estos pasos para preparar el proyecto en tu máquina local:

1.  **Clonar el repositorio**:
    ```bash
    git clone [https://github.com/Nando5P/Interfaces_Navigation_Bar_Menu.git](https://github.com/Nando5P/Interfaces_Navigation_Bar_Menu.git)
    cd Interfaces_Navigation_Bar_Menu
    ```

2.  **Descargar dependencias**:
    La aplicación utiliza el paquete `provider` para la gestión de estados (ViewModels). Ejecuta:
    ```bash
    flutter pub get
    ```

3.  **Preparación de Assets**:
    Asegúrate de que las imágenes de los productos (Estrella Galicia, Tarta de Queso, etc.) están ubicadas en:
    `assets/images/product_1.png` hasta `product_9.png`.

---

## 🚀 3. Ejecución en Diferentes Plataformas

Una vez configurado, puedes lanzar la aplicación dependiendo de tu objetivo:

### 📱 Android
* Conecta un dispositivo físico o inicia un emulador desde Android Studio.
* Ejecuta el comando:
    ```bash
    flutter run
    ```

### 🌐 Web (Google Chrome)
* Ideal para pruebas rápidas de interfaz.
* Ejecuta el comando:
    ```bash
    flutter run -d chrome
    ```

### 💻 Windows Desktop
* Asegúrate de tener habilitado el soporte de escritorio en Flutter.
* Ejecuta el comando:
    ```bash
    flutter run -d windows
    ```

---

## 🏗️ 4. Generación de Ejecutables (Build)

Si deseas obtener la aplicación compilada para distribución (Release), utiliza los siguientes comandos:

* **Generar APK (Android)**:
    ```bash
    flutter build apk --split-per-abi
    ```
    *(El archivo se encontrará en `build/app/outputs/flutter-apk/`)*

* **Generar Versión Web**:
    ```bash
    flutter build web
    ```
    *(Los archivos se encontrarán en la carpeta `build/web/`)*

---

## 🛠 5. Estructura del Proyecto (Referencia)

Para mantenimiento o futuras versiones, esta es la disposición de los archivos clave:
* `lib/models/productos.dart`: Definición del catálogo y modelos de datos.
* `lib/viewmodels/`: Lógica de negocio (Home y Creación de Pedidos).
* `lib/view/`: Interfaces de usuario y pantallas.
* `lib/main.dart`: Punto de entrada y configuración de rutas.

---
**Desarrollado por:** Fernando Parga Fernández  
**Soporte:** 50nando05@gmail.com
