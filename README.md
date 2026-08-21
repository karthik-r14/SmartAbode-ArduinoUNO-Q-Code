# SmartAbode

**SmartAbode** is an Agentic AI-powered smart home system that combines **Physical AI, IoT, and Google ADK** to autonomously monitor and control a home environment.

## ✨ Key Features

* 🤖 **Agentic AI:** Google ADK agent acts as the intelligent brain and makes autonomous decisions.
* 💡 **Adaptive Lighting:** Uses PIR motion detection and LDR ambient-light data to automatically control LED brightness.
* 🌡️ **Environment Monitoring:** Collects sensor data and stores it in Firebase Firestore.
* 📱 **Android App:** Provides manual controls, sensor monitoring, and AI-powered chat interaction.
* 🔥 **Firebase Integration:** Firestore acts as the communication layer between the Android app, AI agent, and hardware.
* 🔌 **Physical AI:** The agent can interact with real-world devices by controlling actuators based on sensor context.

## 🏗️ Architecture

**Sensors → Arduino UNO-Q → Firebase Firestore → Google ADK Agent → Actuators**

The Android app provides a user interface for monitoring and controlling the system. The Google ADK agent can retrieve sensor data from Firebase and control LED lights through the hardware.

## 🛠️ Technology Stack

* **Hardware:** Arduino UNO-Q
* **AI:** Google ADK + Gemini
* **Mobile:** Android + Kotlin
* **Database:** Firebase Firestore
* **Sensors:** PIR, LDR, DHT11
* **Actuators:** LED lights
* **Communication:** Firebase + hardware bridge

## 🚀 Vision

SmartAbode demonstrates how **Agentic AI can move beyond digital assistants and interact with the physical world**, enabling intelligent, context-aware, and autonomous smart-home automation.
