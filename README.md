# Smart Canteen Management

Smart Canteen Management is an IoT-based canteen automation project built with Arduino and ESP modules.

This repository contains firmware for:
- Arduino-side logic (order handling, display/control flow, date-based flow as implemented in sketch)
- ESP-side logic (network communication and kitchen-ready workflow)

## Project Files

### 1. **SMART_CANTEEN_ARD_WITH_DATE.ino**
Arduino Mega/ATmega328P firmware for local point-of-sale terminal

**Key Features:**
- RFID card scanning and user authentication
- 16x2 LCD I2C display with real-time information
- 4x4 Keypad for user interaction and menu navigation
- Shopping cart management (up to 4 items)
- Balance and credit limit tracking
- Order placement and confirmation
- Session timeout protection (60 seconds)
- Sound feedback system (buzzer alerts)
- LED indicators for access control
- Communication with ESP via Serial (9600 baud)
- Presence ping to keep session alive

**Hardware Components:**
- Arduino ATmega328P or Mega
- MFRC522 RFID reader (SPI: pins 9, 10)
- LiquidCrystal I2C 16x2 LCD (0x27 address)
- 4x4 Matrix Keypad
- Buzzer and LED indicators (pins A1-A3)
- Serial connection to ESP-01

### 2. **SMART_CANTEEN_ESP_WITH_KITCHEN_READY.ino**
ESP-01/ESP8266 firmware for web server and cloud integration

**Key Features:**
- WiFi connectivity (configurable SSID/Password)
- Static IP configuration support
- Web server interface (port 80)
- User and menu management (up to 20 users, 20 menu items)
- Order processing and tracking (up to 10 concurrent orders)
- Shopping cart management with price calculation
- Real-time stock management with low-stock alerts
- Transaction history logging (up to 50 transactions)
- Sales analytics dashboard (7-day tracking)
- Kitchen panel for order status updates
- NTP time synchronization (IST timezone)
- EEPROM storage for persistent data
- Admin authentication system
- Online user tracking and presence management
- JSON-based communication protocol

**Hardware Components:**
- ESP-01 or ESP8266 board
- Serial connection to Arduino (RX/TX)
- WiFi antenna

- `SMART_CANTEEN_ARD_WITH_DATE/SMART_CANTEEN_ARD_WITH_DATE.ino`
- `SMART_CANTEEN_ESP_WITH_KITCHEN_READY/SMART_CANTEEN_ESP_WITH_KITCHEN_READY.ino`

## System Architecture

The Smart Canteen Management System is a **distributed IoT solution** with:

1. **Arduino Terminal** (Point-of-Sale) - Handles physical user interactions
2. **ESP Server** (Cloud Interface) - Manages data, users, and web access
3. **Serial Communication** - Real-time bidirectional communication between devices

```
[RFID Card] → [Arduino Terminal] ←→ [Serial] ←→ [ESP-01 WebServer] → [Client/Admin]
[Keypad] → [LCD Display] & [Buzzer] ←→ [9600 baud] ←→ [WiFi Network]
```

## Requirements

**Hardware:**
- Arduino Mega or ATmega328P board
- ESP-01 or ESP8266 board  
- MFRC522 RFID reader module
- 16x2 LiquidCrystal I2C LCD display
- 4x4 Matrix Keypad
- Buzzer and LED indicators
- Serial communication cables

**Software:**
- Arduino IDE (latest stable version recommended)
- Board packages:
  - Arduino (ATmega328P/Mega)
  - ESP8266 by ESP Community (for ESP-01)
- Required Libraries:
  - `Wire.h` (I2C communication)
  - `LiquidCrystal_I2C.h` (LCD control)
  - `MFRC522.h` (RFID reader)
  - `Keypad.h` (Keypad matrix)
  - `ESP8266WiFi.h` (WiFi connectivity)
  - `ESP8266WebServer.h` (Web server)
  - `ArduinoJson.h` (JSON processing)
  - `EEPROM.h` (Data storage)
  - `WiFiUdp.h` (NTP time sync)

## How To Run

### Step 1: Configure WiFi & Network Settings (ESP Only)
Edit `SMART_CANTEEN_ESP_WITH_KITCHEN_READY.ino` and update:
```cpp
const char* ssid = "Your_WiFi_SSID";
const char* password = "Your_WiFi_Password";

// Optional: Static IP Configuration
IPAddress staticIP(10, 29, 113, 100);      // Change to your network
IPAddress gateway(10, 29, 113, 1);
```

### Step 2: Upload Arduino Firmware
1. Open Arduino IDE
2. Open `SMART_CANTEEN_ARD_WITH_DATE.ino`
3. Select: **Tools → Board → Arduino Mega 2560** (or your board type)
4. Select: **Tools → Port → COM[X]**
5. Click **Verify** to compile
6. Click **Upload** to flash

### Step 3: Upload ESP Firmware  
1. Open Arduino IDE (new window or same)
2. Open `SMART_CANTEEN_ESP_WITH_KITCHEN_READY.ino`
3. Select: **Tools → Board → Generic ESP8266 Module** (or NodeMCU 1.0)
4. Select: **Tools → Port → COM[Y]** (ESP-01 port)
5. Click **Verify** to compile
6. Click **Upload** to flash

### Step 4: Power & Test
1. Connect both devices to USB or external power
2. Open **Serial Monitor** on Arduino (Tools → Serial Monitor, **9600 baud**)
3. Check ESP console for WiFi connection message (**115200 baud**)
4. Access web interface at ESP IP address (e.g., `http://10.29.113.100`)
5. Test RFID card scan on Arduino terminal

## Wiring & Communication

- **Arduino ↔ ESP Serial Connection:**
  - Arduino TX (pin 1) → ESP RX
  - Arduino RX (pin 0) → ESP TX
  - Common GND between both devices
- **Baud Rate:** 9600 (Arduino), 115200 (ESP debug)

## Configuration & Customization

### Arduino Configuration
- **RFID Reader:** Adjust `SS_PIN` (9) and `RST_PIN` (10) if using different pins
- **LCD Address:** Verify I2C address (default: `0x27`). Use `I2C Scanner` sketch if unsure
- **Session Timeout:** Modify `SESSION_TIMEOUT` (default: 60 seconds)
- **Maximum Items:** Adjust `MAX_MENU` (8 items) and `MAX_CART` (4 items)
- **Buzzer/LED Pins:** Update `BUZZER` (A1), `LED_OK` (A2), `LED_DENY` (A3)

### ESP Configuration
- **WiFi:** Update SSID, password, and static IP as needed
- **Admin Panel:** Credentials are `admin:canteen123` (change in code)
- **User Database:** Up to 20 users in EEPROM
- **Menu Database:** Up to 20 menu items
- **Stock Threshold:** Low-stock alert at 10 items (adjust `LOW_STOCK_THRESHOLD`)
- **Timezone:** IST configured (UTC+5:30); modify `gmtOffset_sec` for other timezones

## Protocol: Arduino ↔ ESP Serial Communication

**Example Messages:**
```
Arduino → ESP:
  UID:<CARD_UID>                    // Request user authentication
  MENU                              // Request menu items
  ONLINE:<UID>                      // User session started
  OFFLINE:<UID>                     // User session ended
  ORDER_START ... ORDER_END         // Place new order

ESP → Arduino:
  VALID,<NAME>,<BAL>,<USED>,<LIMIT> // User authentication response
  ITEM,<KEY>,<NAME>,<PRICE>,<STOCK> // Menu item
  ORDER_ID:<ID>                      // Order confirmation
  BAL_UPDATE,<UID>,<BAL>,<USED>,<LIMIT> // Balance update notification
```

## Notes

- **Critical:** Update WiFi credentials in ESP sketch **before uploading**
- **Synchronization:** Keep command formats consistent between both sketches
- **Baud Rate:** Arduino uses **9600 baud**, ESP uses **115200 baud** for debugging
- **I2C Address:** Verify LCD I2C address (typically 0x27 or 0x3F)
- **Flash Size:** ESP-01 has limited storage; minified HTML included
- **EEPROM:** ESP uses 4096 bytes for user, menu, and transaction data
- **Testing:** Use **Serial Monitor** to verify communication between devices

## Git Quick Commands

After making changes:

```bash
git add .
git commit -m "Update firmware"
git push
```

## Author

Akash Krishna
