# 📱 SignSpeak AI - Mobile App

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)](#)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)](#)
[![TensorFlow](https://img.shields.io/badge/TensorFlow_Lite-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)](#)

## 📌 Descripción del Proyecto

Aplicación móvil desarrollada en **Flutter** para el proyecto de titulación **SignSpeak AI**. Su objetivo principal es romper las barreras de comunicación entre personas sordas y oyentes, capturando gestos a través de la cámara en tiempo real para traducirlos a texto y audio (TTS), además de realizar la conversión inversa mediante un avatar.

---

## 🛠️ Tecnologías Utilizadas

* **Framework Móvil:** Flutter
* **Lenguaje de Programación:** Dart
* **Visión por Computadora:** Camera Plugin, MediaPipe Hand Tracking
* **Inferencia de IA:** TensorFlow Lite (TFLite)
* **Síntesis de Voz:** `flutter_tts` (Text-to-Speech)
* **Almacenamiento Local:** SQLite / Shared Preferences

---

## 📲 Funcionalidades Principales

* **📹 Captura en Tiempo Real:** Reconocimiento de señas procesando el flujo de la cámara.
* **🗣️ Traducción a Texto y Audio:** Conversión instantánea de gestos a voz clara mediante TTS.
* **🤖 Texto a Lenguaje de Señas:** Interpretación visual animada mediante avatar.
* **📜 Historial Local:** Registro de traducciones previas consultables por fecha.

---

## 👨‍💻 Mis Contribuciones

* **⚙️ Integración de Cámara & Hardware:** Configuración y gestión de la cámara del dispositivo móvil, control de permisos en tiempo real y optimización del flujo de captura.
* **📲 Interfaz de Detección:** Desarrollo de las pantallas clave de detección de señas, captura en vivo y presentación de resultados en Flutter.
* **🔗 Consumo de API REST:** Conexión de la app con el backend en Django para el envío de datos, autenticación y registro del historial.
* **📐 Ingeniería del Proyecto:** Co-diseño del modelo de base de datos, diagramado UML, levantamiento de requerimientos y prototipado UI/UX del sistema.

---
## 📸 Capturas de la Aplicación Móvil (UI/UX)

| Autenticación de Usuario | Detección de Señas (Cámara) |
| :---: | :---: |
| ![Login](./screenshots/01-login.jpeg) | ![Detección Cámara](./screenshots/02-deteccion-camara.jpeg) |

| Traducción  | Resultado y Avatar |
| :---: | :---: |
| ![Traducción Texto](./screenshots/03-traduccion.jpeg) | ![Resultado](./screenshots/04-traduccion-avatar.jpeg) |

---
## 🔗 Repositorios del Ecosistema SignSpeak AI

* ⚙️ **Backend API (Python):** [backend-LenguaSeniasM5A](https://github.com/Bfarez21/backend-LenguaSeniasM5A)
* 💻 **Frontend Web (React):** [Lengua-frontend-M5A](https://github.com/Bfarez21/Lengua-frontend-M5A)
* 📱 **App Móvil (Flutter):** [SignSpeak AI - Mobile App](https://github.com/Bfarez21/SignSpeak-AI---Mobile-App)
