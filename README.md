# Hyperwisor IoT Examples 🚀

This repository contains example projects demonstrating the **Hyperwisor IoT** library — a powerful abstraction layer for **ESP32-based IoT devices**.  
It simplifies Wi-Fi provisioning, real-time communication, OTA firmware updates, and GPIO management, helping developers build connected devices with minimal code.

---

## 🌍 About Hyperwisor IoT

**Hyperwisor IoT** provides:
- Seamless Wi-Fi provisioning (with web-based AP fallback)
- Real-time communication via **nikolaindustry-realtime**
- OTA firmware updates with version tracking
- JSON command parsing and routing
- Persistent configuration storage
- Smart GPIO and task management

It allows you to focus on *what your IoT device should do*, not on the complex connectivity layers.

📦 **Key Features**
- 🚀 Automatic Wi-Fi connection using stored credentials  
- 🌐 AP-mode fallback + provisioning portal  
- 📡 Real-time communication using `nikolaindustry-realtime`  
- 🧠 JSON command parser with custom handlers  
- 🔁 Continuous event loop for real-time + HTTP handling  
- 🔄 OTA firmware updates  
- 🛠️ GPIO control via commands (e.g., `pinMode`, `digitalWrite`)  
- 🔐 Preferences-based storage and smart routing

---

## 📁 Project Structure

| Folder | Description |
|--------|-------------|
| `example_1_basic_setup` | Demonstrates basic initialization and connection using Hyperwisor IoT. |

_More examples will be added soon, including GPIO control, OTA update, and JSON command parsing._

---

## ⚙️ Installation Guide

### Step 1 — Install the Library
1. Download the **Hyperwisor IoT** library from [GitHub](<https://github.com/nikolaindustry/hyperwisor-iot-arduino-library/tree/main>).
2. In Arduino IDE, go to **Sketch → Include Library → Add .ZIP Library...**  
3. Select the downloaded `hyperwisor-iot-arduino-library-main`.

OR
If you prefer manual installation:
1. Clone or download this repository.
2. Place the folder into your Arduino `libraries/` directory.
   
### Step 2 — Install Board Support
Ensure **ESP32 Board** support is installed via **Boards Manager**:
1. Open **Tools → Board → Boards Manager...**
2. Search for “ESP32” and install the official package.

---

## 🚀 Getting Started

1. Clone this repository:
   ```bash
   git clone https://github.com/<Anushka-246>/hyperwisor-iot-examples.git
