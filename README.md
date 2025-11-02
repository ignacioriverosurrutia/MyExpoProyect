# 🔑 myexpoproyect  (Demo de Autenticación)

Aplicación móvil simple desarrollada con Expo y React Native que implementa un flujo de autenticación básico y navegación por pestañas.

---

## 📋 Descripción

Este proyecto implementa una pantalla de inicio de sesión que valida un email y una contraseña específica. Una vez autenticado, el usuario es dirigido a una sección principal con dos pestañas: "Home" (bienvenida) y "Perfil" (que muestra el email del usuario).

### 🎬 Recorrido de Evaluación (Prof. Boris Belmar Muñoz)

Video-recorrido de la evaluación de la aplicación:

**[Ver Demo en Loom](https://www.loom.com/share/27d6ffde64e048e1afc9562025b3f643)**

---

## 🚀 Instalación y Ejecución

### Prerrequisitos
* Node.js >= 18.0.0
* npm
* Expo CLI (`npm install -g expo-cli`)

### Instalación

1.  Clona el repositorio:
    ```bash
    git clone <URL-DE-TU-REPOSITORIO>
    ```
2.  Ingresa al directorio del proyecto:
    ```bash
    cd myexpoproyect
    ```
3.  Instala las dependencias:
    ```bash
    npm install
    ```

### Ejecutar

1.  Inicia el servidor de desarrollo de Expo:
    ```bash
    npm start
    ```
2.  Una vez iniciado, puedes:
    * 📱 **Expo Go:** Escanear el código QR con la app Expo Go.
    * 🤖 **Android:** Ejecutar `npm run android` (o presionar `a` en la terminal).
    * 🍎 **iOS:** Ejecutar `npm run ios` (o presionar `i` en la terminal).
    * 🌐 **Web:** Ejecutar `npm run web` (o presionar `w` en la terminal).

---

## 🔐 Credenciales de Acceso

Para probar la aplicación, utiliza las siguientes credenciales:

* **Email:** (cualquier email)
* **Contraseña:** `1234`

---

## ⚡ Funcionalidades Principales

* 🔐 **Flujo de Autenticación:** Pantalla de login que valida un email y una contraseña.
* 🛡️ **Validación Simple:** Lógica específica donde solo la contraseña "1234" es válida.
* 🔔 **Mensajes de Error:** Muestra "Contraseña incorrecta" si la validación falla.
* 🏛️ **Gestión de Estado (Context):** Usa `AuthContext` para gestionar la sesión y el email del usuario.
* 🧭 **Navegación por Pestañas:** Al loguearse, muestra las pestañas "Home" y "Perfil".
* 👤 **Perfil Dinámico:** La pantalla de perfil muestra el email utilizado para iniciar sesión.

---

## 📱 Pantallas y Navegación

### 🔑 Login (app/(auth)/login.tsx)

* Campo de Email.
* Campo de Password (modo seguro).
* Botón de "Iniciar Sesión".
* Valida que la contraseña sea "1234" para conceder el acceso.

### 🏠 Home (app/(tabs)/index.tsx)

* Pantalla principal de bienvenida.
* Es la primera pestaña (index) de la navegación para usuarios autenticados.

### 👤 Perfil (app/(tabs)/profile.tsx)

* Muestra el email del usuario que ha iniciado sesión.
* Obtiene la información del email desde `AuthContext`.

---

## 🛠️ Stack Tecnológico

* React Native & Expo
* TypeScript
* Expo Router (navegación basada en archivos)
* React Context API (para gestión de estado)
* `@react-navigation/native`
* `react-native-safe-area-context`

---

## 📁 Estructura del Proyecto