# Smart Canteen Management

Smart Canteen Management is an IoT-based canteen automation project built with Arduino and ESP modules.

This repository contains firmware for:
- Arduino-side logic (order handling, display/control flow, date-based flow as implemented in sketch)
- ESP-side logic (network communication and kitchen-ready workflow)

---

## ⚡ Quick Start Cheat Sheet

**Building Time:** 4-6 hours | **Soldering Time:** 2-3 hours (optional)

### Essential Connections (Copy This!)
```
Arduino D9 → RFID SS        | Arduino A1 → Buzzer
Arduino D13 → RFID SCK      | Arduino A2 → Green LED  
Arduino D11 → RFID MOSI     | Arduino A3 → Red LED
Arduino D12 → RFID MISO     | Arduino A4 → LCD SDA (I2C)
Arduino D10 → RFID RST      | Arduino A5 → LCD SCL (I2C)
Arduino D0 (RX) → ESP TX    | Arduino D2-D5 → Keypad Rows
Arduino D1 (TX) → ESP RX    | Arduino D6-D8, A0 → Keypad Cols
```

### Before You Power On ✓
- [ ] Check 5V rail reads 5V with multimeter
- [ ] Check 3.3V rail reads 3.3V with multimeter
- [ ] Verify no shorts between power and ground
- [ ] Confirm all GND connections are secure

### First Test (5 minutes)
1. Upload `SMART_CANTEEN_ARD_WITH_DATE.ino`
2. Open Serial Monitor (9600 baud)
3. You should see boot messages
4. Scan an RFID card - should show UID

### Useful Links in This README
- **[Complete Hardware Wiring Guide](#complete-hardware-wiring-guide)** - Pin-by-pin connections
- **[Step-by-Step Assembly](#step-by-step-assembly-guide)** - How to build it
- **[Troubleshooting](#testing--troubleshooting)** - Common issues and fixes
- **[Component List](#component-shopping-list)** - What to buy

---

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

## Complete Hardware Wiring Guide

### Power Supply Connections
- **12V Input Power** → DC Jack
- **5V Rail** (regulated) → Arduino, RFID Reader, LCD, Keypad, LEDs
- **3.3V Rail** (regulated) → ESP-01 WiFi module
- **GND** → Common ground for all components

### Arduino (ATmega328P) to Components

#### RFID Reader (MFRC522) - SPI Protocol
| Component | Arduino Pin | Pin Name | Notes |
|-----------|------------|----------|-------|
| MFRC522 SDA | Pin 9 | PB1 | Slave Select (SS) |
| MFRC522 SCK | Pin 13 | PB5 | SPI Clock |
| MFRC522 MOSI | Pin 11 | PB3 | SPI Data Out |
| MFRC522 MISO | Pin 12 | PB4 | SPI Data In |
| MFRC522 RST | Pin 10 | PB2 | Reset Pin |
| MFRC522 GND | GND | - | Ground |
| MFRC522 3.3V | 3.3V Rail | - | Power (from regulator) |

#### LCD 16x2 (I2C Address: 0x27)
| Component | Arduino Pin | Connection Type | Notes |
|-----------|------------|-----------------|-------|
| LCD SDA | A4 (PC4) | I2C Data | Pull-up resistors already on module |
| LCD SCL | A5 (PC5) | I2C Clock | - |
| LCD VCC | 5V | Power | - |
| LCD GND | GND | Ground | - |

#### 4x4 Matrix Keypad
| Keypad Row | Arduino Pin | Keypad Col | Arduino Pin |
|-----------|-----------|-----------|-----------|
| Row 1 | D2 (PD2) | Col 1 | D6 (PB0) |
| Row 2 | D3 (PD3) | Col 2 | D7 (PD6) |
| Row 3 | D4 (PD4) | Col 3 | D8 (PB0) |
| Row 4 | D5 (PD5) | Col 4 | A0 (PC0) |

**Keypad Layout:**
```
1 2 3 A
4 5 6 B
7 8 9 C
* 0 # D
```

#### Audio & Indicator Outputs
| Component | Arduino Pin | Type | Notes |
|-----------|------------|------|-------|
| Buzzer (Speaker) | A1 (PC1) | Output | Active buzzer or piezo with driver circuit |
| LED OK (Green) | A2 (PC2) | Output | 220Ω current-limiting resistor |
| LED DENY (Red) | A3 (PC3) | Output | 220Ω current-limiting resistor |
| GND | GND | Ground | - |

#### Serial Communication with ESP-01
| Connection | Arduino Pin | ESP Pin | Baud Rate |
|-----------|-----------|---------|-----------|
| TX | D1 (TXD) | RX | 9600 |
| RX | D0 (RXD) | TX | 9600 |
| GND | GND | GND | - |

### ESP-01 WiFi Module Connections
| ESP Pin | Connection | Voltage | Notes |
|---------|-----------|---------|-------|
| VCC | 3.3V Rail | 3.3V | Use regulated supply with 100μF capacitor |
| GND | Ground | GND | Common ground |
| TX | Arduino D0 | 3.3V | Serial TX to Arduino RX |
| RX | Arduino D1 | 3.3V | Serial RX from Arduino TX |
| CH_PD | 3.3V | 3.3V | Chip enable (always high) |
| RST | 3.3V | 3.3V | Reset (pulled high for normal operation) |

### Complete Pin Mapping Summary

```
ARDUINO PINS USED:
D0  (PD0/RXD)  ← ESP TX (Serial)
D1  (PD1/TXD)  → ESP RX (Serial)
D2  (PD2)      → Keypad Row 1
D3  (PD3)      → Keypad Row 2
D4  (PD4)      → Keypad Row 3
D5  (PD5)      → Keypad Row 4
D6  (PB0)      → Keypad Col 1
D7  (PD6)      → Keypad Col 2
D8  (PB0)      → Keypad Col 3
D9  (PB1)      → RFID SS (Chip Select)
D10 (PB2)      → RFID RST (Reset)
D11 (PB3)      → RFID MOSI (SPI)
D12 (PB4)      → RFID MISO (SPI)
D13 (PB5)      → RFID SCK (SPI Clock)
A0  (PC0)      → Keypad Col 4
A1  (PC1)      → Buzzer
A2  (PC2)      → LED OK (Green)
A3  (PC3)      → LED DENY (Red)
A4  (PC4)      → LCD SDA (I2C)
A5  (PC5)      → LCD SCL (I2C)
```

## Component Shopping List

### Main Components
| Component | Qty | Part Number | Purpose |
|-----------|-----|-------------|---------|
| Arduino ATmega328P / Uno | 1 | Arduino Uno R3 | Main microcontroller |
| ESP-01 WiFi Module | 1 | ESP8266 ESP-01 | WiFi & Cloud connectivity |
| MFRC522 RFID Reader | 1 | MFRC522 13.56MHz | Card authentication |
| LCD 16x2 I2C | 1 | 1602A I2C Module | User display |
| 4x4 Matrix Keypad | 1 | 4x4 Membrane Keypad | User input |
| Buzzer (5V) | 1 | Active/Passive Buzzer | Audio feedback |
| LED Green | 1 | 5mm LED 2V-3V | Access granted indicator |
| LED Red | 1 | 5mm LED 2V-3V | Access denied indicator |

### Power Supply & Voltage Regulation
| Component | Qty | Specification | Purpose |
|-----------|-----|---------------|---------|
| DC Power Jack | 1 | 12V 2A | Main input |
| Voltage Regulator | 1 | LM7805 (5V) | 5V for Arduino & sensors |
| Voltage Regulator | 1 | LM1117 (3.3V) | 3.3V for ESP-01 |
| Capacitor | 2 | 1000μF 16V | Input filtering |
| Capacitor | 2 | 100μF 16V | Output filtering |
| Electrolytic Caps | 4 | 10μF 25V | Bypass capacitors |

### Passive Components & Protection
| Component | Qty | Value | Purpose |
|-----------|-----|-------|---------|
| Resistor | 2 | 330Ω 1/4W | LED current limiting |
| Resistor | 2 | 1kΩ 1/4W | Pull-up/Protection |
| Resistor | 1 | 470Ω 1/4W | Buzzer series resistor |
| Diode | 1 | 1N4007 | Power supply protection |
| Crystal Oscillator | 1 | 16MHz | Arduino clock |

### Connectors & Miscellaneous
| Component | Qty | Specification | Purpose |
|-----------|-----|---------------|---------|
| USB-B Cable | 1 | Standard | Arduino programming |
| FTDI USB Adapter | 1 | 5V/3.3V | ESP-01 programming (optional) |
| Breadboard | 1 | 400-pin minimum | Prototyping |
| Jumper Wires | 50+ | 22AWG | Connections |
| Soldering Kit | 1 | Solder + Iron | For permanent PCB |

---

## Step-by-Step Assembly Guide

### Phase 1: Power Supply Setup (Most Important - Do This First!)

**Note:** Get the power supply right to avoid frying components!

1. **Build the 5V Regulator Section:**
   - Connect 12V+ from power jack to LM7805 input pin
   - Connect LM7805 GND to power jack GND
   - Connect LM7805 output (5V) through 1000μF capacitor to ground
   - Add 100μF capacitor on output for stability
   - Test with multimeter: should show 5V between output and GND

2. **Build the 3.3V Regulator Section:**
   - Connect 5V output from LM7805 to LM1117 input
   - Connect LM1117 GND to power jack GND
   - Connect LM1117 output (3.3V) through 1000μF capacitor to ground
   - Add 100μF capacitor on output
   - Test with multimeter: should show 3.3V between output and GND

3. **Add Protection Diode:**
   - Place 1N4007 diode on 12V input (cathode side first) to prevent reverse polarity damage

**✓ Verify:** Before proceeding, test both voltage rails with a multimeter!

---

### Phase 2: Arduino Microcontroller Setup

1. **Install Crystal & Capacitors:**
   - Connect 16MHz crystal across XTAL1 and XTAL2 pins
   - Add 10μF capacitors from each crystal pin to ground

2. **Connect Power:**
   - VCC pins → 5V rail
   - GND pins → Ground rail
   - Add 100μF bypass capacitor near VCC and GND

3. **Add Reset Circuit:**
   - Connect a 10kΩ resistor from RESET to 5V (pull-up)
   - Keep reset button available for manual reset (optional)

**✓ Verify:** Arduino should power on without issues

---

### Phase 3: RFID Reader Connection (SPI Protocol)

The RFID reader uses SPI (Serial Peripheral Interface). Make these connections carefully:

```
MFRC522          Arduino Pin    Connection Type
─────────────────────────────────────────────
SDA         →    D9 (PB1)       Chip Select
SCK         →    D13 (PB5)      SPI Clock
MOSI        →    D11 (PB3)      Data to Reader
MISO        →    D12 (PB4)      Data from Reader
RST         →    D10 (PB2)      Reset Pin
3.3V        →    3.3V Rail      Power
GND         →    GND            Ground
```

**Important:** MFRC522 is a 3.3V device but the 5V Arduino pins are usually tolerant of 3.3V input. However:
- For maximum safety, add pull-up resistors (4.7kΩ) on SPI lines if you see communication issues
- Alternatively, use a level shifter module if you want to be extra careful

**✓ Test:** Upload the code and scan a card - you should see UID in Serial Monitor

---

### Phase 4: LCD 16x2 I2C Connection

The I2C protocol is simple - just 4 wires:

```
LCD I2C         Arduino Pin    Connection Type
────────────────────────────────────────────
GND        →    GND            Ground
VCC        →    5V             Power
SDA        →    A4 (PC4)       I2C Data Line
SCL        →    A5 (PC5)       I2C Clock Line
```

**Why I2C is awesome:**
- Only 2 data lines (compared to 16 parallel lines for regular LCD)
- Default address is usually 0x27 (some modules use 0x3F)
- If your LCD doesn't appear, run an I2C Scanner sketch to find the actual address

**✓ Test:** You should see "Smart Canteen" boot message on LCD

---

### Phase 5: 4x4 Matrix Keypad Connection

The keypad has 8 pins total (4 rows + 4 columns):

```
KEYPAD PINS           Arduino Pins
────────────────────────────────
Row 1 (Bottom)   →    D2 (PD2)
Row 2            →    D3 (PD3)
Row 3            →    D4 (PD4)
Row 4 (Top)      →    D5 (PD5)
Col 1 (Left)     →    D6 (PB0)
Col 2            →    D7 (PD6)
Col 3            →    D8 (PB0)
Col 4 (Right)    →    A0 (PC0)
```

**Keypad Layout (when looking at the face):**
```
1 | 2 | 3 | A
─────────────
4 | 5 | 6 | B
─────────────
7 | 8 | 9 | C
─────────────
* | 0 | # | D
```

**Note:** This is a membrane keypad. There's no polarity - just make sure rows and columns are connected to the right pins.

**✓ Test:** Press buttons and watch the Serial Monitor for key press detection

---

### Phase 6: Audio & Visual Feedback

These are simple output devices:

```
COMPONENT        Arduino Pin    Notes
────────────────────────────────────────
Buzzer       →   A1 (PC1)      Use 220Ω resistor to limit current
LED Green    →   A2 (PC2)      Use 330Ω resistor (current limiting)
LED Red      →   A3 (PC3)      Use 330Ω resistor (current limiting)
All GND      →   GND Rail      Common ground
```

**Buzzer Wiring:**
- Connect buzzer positive through 220Ω resistor to A1
- Connect buzzer negative to GND
- Arduino provides PWM signal on A1

**LED Wiring:**
- Connect LED anode (+) through 330Ω resistor to A2 (green) or A3 (red)
- Connect LED cathode (-) to GND
- Green LED = Access Granted, Red LED = Access Denied

**✓ Test:** You should hear buzzer beeps and see LED blinks during system startup

---

### Phase 7: Serial Communication Bridge to ESP-01

This is the link between Arduino and the WiFi cloud:

```
ARDUINO    →    ESP-01         Connection Type
─────────────────────────────────────────────
D1 (TX)    →    RX (GPIO 3)    Serial TX (5V to 3.3V OK)
D0 (RX)    →    TX (GPIO 1)    Serial RX (3.3V from TX)
GND        →    GND            Common ground
-          →    CH_PD          Always connect to 3.3V (chip enable)
-          →    RST            Always connect to 3.3V (active high)
```

**Critical:** The Arduino TX line at 5V going into ESP RX (3.3V) is usually fine, but if you have issues:
- Add a 1kΩ + 2kΩ voltage divider on TX line to drop 5V to ~3.3V
- Or use a proper I2C level shifter module

**Serial Configuration:**
- Both devices communicate at **9600 baud**
- Arduino IDE Serial Monitor: Set to 9600 baud to see Arduino messages
- ESP debug output: 115200 baud (optional, for troubleshooting)

**✓ Test:** 
- Upload Arduino code and open Serial Monitor (9600 baud)
- You should see messages like "UID:" when debugging

---

### Phase 8: ESP-01 WiFi Module Setup

1. **Power Supply (Critical):**
   - ESP-01 MUST have clean 3.3V power with at least 100μF capacitor
   - ESP can draw 70-150mA during WiFi transmission - cheap USB cables often fail here!

2. **Connections:**
   - Connect all to 3.3V rail through voltage regulator
   - CH_PD pin must be connected to 3.3V (chip enable)
   - RST pin to 3.3V for normal operation
   - TX/RX connected to Arduino as described above

3. **Programming (One-time setup):**
   - Use FTDI USB adapter or Arduino as programmer
   - Select "Generic ESP8266 Module" in Arduino IDE
   - Upload firmware at 115200 baud
   - Then set to 9600 baud in code for Arduino communication

**✓ Test:** 
- After upload, power cycle the ESP
- Check Serial Monitor for "Connected to WiFi" messages

---

### PCB Reference Documentation

Refer to the detailed circuit diagrams in the `PCB/` folder:

- **`CIRCUIT DIAGRAM.png`** - Complete schematic showing all connections
- **`TOP LAYER.pdf`** - PCB top layer routing
- **`BOTTOM LAYER.pdf`** - PCB bottom layer (if using custom PCB)

These files show exactly how everything should be wired together. If you're building a prototype on breadboard, follow the circuit diagram carefully.

---

## Testing & Troubleshooting

### Initial Power-On Checklist

Before uploading any code, physically verify:

1. ✓ Verify **all ground connections** are secure and connected
2. ✓ Test **5V rail** with multimeter (should be 4.8V - 5.2V)
3. ✓ Test **3.3V rail** with multimeter (should be 3.0V - 3.6V)
4. ✓ Check **no shorts** between 5V and GND, 3.3V and GND
5. ✓ Verify **LED polarity** (long leg to positive)
6. ✓ Make sure **RFID reader is securely seated** if using module
7. ✓ Ensure **LCD I2C module is plugged in correctly**
8. ✓ Press all keypad buttons to check for stuck keys

### Common Issues & Solutions

| Issue | Probable Cause | Solution |
|-------|----------------|----------|
| **Arduino won't upload code** | USB driver not installed | Install CH340/FTDI drivers, try different USB port |
| **LCD shows nothing** | Wrong I2C address | Run I2C Scanner sketch, update address in code |
| **LCD shows garbage text** | Contrast not set | Adjust potentiometer on back of LCD module |
| **RFID card won't scan** | SPI pins wrong or loose | Double-check pins 9-13, reseat MFRC522 module |
| **Keypad buttons don't work** | Row/Column pins swapped | Verify pin assignments match your wiring |
| **Buzzer silent** | Wrong pin or inverted logic | Check A1 pin, verify buzzer polarity |
| **LEDs don't light** | Polarity reversed or resistor value wrong | Check LED orientation, use 330Ω resistor |
| **ESP won't connect to WiFi** | Wrong credentials or weak signal | Verify SSID/password in code, move closer to router |
| **Serial communication fails** | Baud rate mismatch | Set Arduino to 9600, ESP debug to 115200 |
| **Voltage too low** | Weak power supply | Use 12V 2A+ supply, check cable quality |

### Quick Diagnostic Tests

**Test 1: Power Supply**
```
Use multimeter in DC voltage mode:
- Touch to 12V rail → Should read ~12V
- Touch to 5V rail → Should read ~5V
- Touch to 3.3V rail → Should read ~3.3V
All readings measured from respective pin to GND
```

**Test 2: RFID Communication**
Upload this simple test sketch:
```cpp
#include <SPI.h>
#include <MFRC522.h>

#define SS_PIN 9
#define RST_PIN 10
MFRC522 mfrc522(SS_PIN, RST_PIN);

void setup() {
  Serial.begin(9600);
  SPI.begin();
  mfrc522.PCD_Init();
  Serial.println("RFID Ready");
}

void loop() {
  if (mfrc522.PICC_IsNewCardPresent()) {
    if (mfrc522.PICC_ReadCardSerial()) {
      Serial.print("Card UID: ");
      for (byte i = 0; i < mfrc522.uid.size; i++) {
        Serial.print(mfrc522.uid.uidByte[i] < 0x10 ? " 0" : " ");
        Serial.print(mfrc522.uid.uidByte[i], HEX);
      }
      Serial.println();
      mfrc522.PICC_HaltA();
    }
  }
}
```

**Test 3: LCD I2C Scanner**
Find your LCD's actual I2C address:
```cpp
#include <Wire.h>

void setup() {
  Serial.begin(9600);
  Wire.begin();
  Serial.println("I2C Scanner Started");
}

void loop() {
  for (byte i = 8; i < 120; i++) {
    Wire.beginTransmission(i);
    if (Wire.endTransmission() == 0) {
      Serial.print("Found device at 0x");
      Serial.println(i, HEX);
    }
  }
  delay(5000);
}
```

**Test 4: Keypad Matrix Test**
Identify which keypad button corresponds to which key:
```cpp
#include <Keypad.h>

const byte ROWS = 4;
const byte COLS = 4;
char keys[ROWS][COLS] = {
  {'1', '2', '3', 'A'},
  {'4', '5', '6', 'B'},
  {'7', '8', '9', 'C'},
  {'*', '0', '#', 'D'}
};
byte rowPins[ROWS] = {2, 3, 4, 5};
byte colPins[COLS] = {6, 7, 8, A0};
Keypad keypad = Keypad(makeKeymap(keys), rowPins, colPins, ROWS, COLS);

void setup() {
  Serial.begin(9600);
}

void loop() {
  char key = keypad.getKey();
  if (key) {
    Serial.print("Pressed: ");
    Serial.println(key);
  }
}
```

**Test 5: Serial Communication Between Arduino and ESP**
- Upload firmware to both devices
- Open Arduino Serial Monitor (9600 baud)
- Scan an RFID card - should print `UID:` followed by card ID
- Check ESP serial output (115200 baud) for `ONLINE:` message

---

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

## Notes & Best Practices

### Before You Start Building

- **Read the circuit diagram first** - Spend 10 minutes understanding the flow from power supply through to outputs
- **Organize your components** - Separate active components (ICs) from passive ones (resistors, caps) to avoid mixing them up
- **Label everything as you build** - Use masking tape and a marker to label all connections
- **Take photos** - Photograph your breadboard from multiple angles for reference if you need to troubleshoot

### Critical Configuration Steps

1. **WiFi Credentials (MUST DO):**
   - Open `SMART_CANTEEN_ESP_WITH_KITCHEN_READY.ino`
   - Find lines: `const char* ssid = "...";` and `const char* password = "...";`
   - Replace with your WiFi network name and password
   - If you don't do this, ESP won't connect and the system won't work

2. **Static IP Setup (Optional but Recommended):**
   - Decide what IP address you want for your system (e.g., 192.168.1.100)
   - Set `#define USE_STATIC_IP true`
   - Update `staticIP`, `gateway`, and `subnet` to match your network
   - This way you know exactly where to access the web interface

3. **Arduino Serial Ports:**
   - Make absolutely sure Arduino and ESP are on the same baud rate (9600)
   - If communication fails, check this first!
   - Arduino Serial Monitor should be set to 9600 baud
   - ESP debug output (optional) is 115200 baud

### Hardware Tips & Tricks

- **Voltage Regulator Overheating?**
  - Add a heat sink to LM7805 if drawing > 1A
  - Ensure good ventilation around the regulator
  
- **ESP-01 WiFi Weak?**
  - Move antenna away from metal parts
  - Keep power cable short and thick
  - Add 100μF capacitor right at ESP power pins
  
- **RFID Not Reading Consistently?**
  - Make sure card is perpendicular to reader antenna
  - Try different cards - some are read-only or have issues
  - Check that SPI bus is isolated from noisy signals
  
- **Keypad False Triggers?**
  - Add 10-100nF capacitors across row pins to ground
  - This filters electrical noise from keypresses
  
- **LCD Ghost Characters?**
  - Adjust the contrast potentiometer on the back
  - Add 100nF capacitor on I2C lines for noise filtering

### Firmware Updates

When updating code:
1. Always **backup the original code** before making changes
2. Test changes on **breadboard first** before soldering
3. Keep a **logfile** of what you changed and why
4. Use **version control** (git) to track changes
5. **Comment your changes** so future you understands what you did

### Power Supply Considerations

This system needs stable power. Here's what NOT to do:

- ❌ Don't use cheap USB power banks - they have noisy output
- ❌ Don't use wall adapters with long thin cables
- ❌ Don't skip the electrolytic capacitors - they're not optional
- ❌ Don't daisy-chain multiple regulators on one power supply

**DO:** Use a dedicated 12V 2A+ power supply with thick cables and proper heatsinks.

### EEPROM Data Storage (ESP)

The ESP has limited EEPROM (4096 bytes):
- **0-1000:** User data (20 users max)
- **1000-3500:** Menu items (20 items max)
- **3500-4096:** Configuration and settings

If you add more features, you'll need to optimize storage or use external EEPROM.

### Baud Rate Mismatch - The #1 Problem

If absolutely nothing works, here's the most likely culprit:

```
What the code expects:  Arduino serial → 9600 baud
What users often set:   Arduino IDE Serial Monitor → 115200 baud (default)
Result: Garbage characters and failed authentication
```

**FIX:** Always set Serial Monitor to 9600 baud before testing!

### Serial Communication Protocol Reference

**Format:**
- All messages end with newline character `\n`
- Uppercase commands, lowercase values
- No spaces between fields

**Arduino sends (requests):**
- `UID:xxxxx` → Ask ESP to authenticate this card
- `MENU` → Request full menu
- `ONLINE:xxxxx` → Notify ESP user is online
- `OFFLINE:xxxxx` → Notify ESP user went offline
- `ORDER_START` → Begin order transmission

**ESP sends (responses):**
- `VALID,name,balance,creditused,creditlimit` → User authenticated
- `INVALID` → Card not recognized
- `ITEM,key,name,price,stock` → Menu item data
- `ORDER_ID:123` → Order confirmation
- `BAL_UPDATE,...` → Balance changed remotely

---

## System Operation Guide

### For End Users (Canteen Customers)

Once the system is running, here's how customers use it:

1. **Scan RFID Card**
   - Hold RFID card 2-5cm near the reader
   - Green LED lights up → Access granted
   - Red LED lights up → Card not recognized
   - LCD shows welcome message with your name

2. **Browse Menu Items**
   - Press **A** button to move to next item
   - Press **B** button to go to previous item
   - LCD shows: Item name, price, stock quantity, current position

3. **Add Items to Cart**
   - When viewing an item, press **C** button
   - Enter quantity (1-99) using number buttons
   - Press **C** again to confirm
   - LCD shows "Added to Cart!"

4. **View Shopping Cart**
   - Press **#** button to see cart contents
   - Use A/B buttons to scroll through items in cart
   - Shows item name, quantity, and subtotal

5. **Place Order**
   - Press **\*** (asterisk) button when ready
   - LCD shows total amount
   - Press **C** to confirm, **D** to cancel
   - System processes payment and confirms order

6. **Check Balance**
   - Press **2** button
   - Shows available wallet balance and credit remaining
   - Automatically updates from server

7. **Quick Reference While Using**
   - Press **0** button for help menu
   - Shows all available keypad functions
   - Navigate through help pages with A/B buttons

### For Administrators (Web Interface)

Access the web interface at: `http://<ESP-IP-ADDRESS>` (e.g., `http://10.29.113.100`)

**Admin Login:**
- Username: `admin`
- Password: `canteen123` (change in code for security!)

**What You Can Do:**
- Add/remove/edit users and their balances
- Create and update menu items with prices and quantities
- View real-time order history and transactions
- Check daily sales reports and analytics
- Manage system lock status (close canteen if needed)
- View online users and sessions
- Process stock alerts
- Update user credit limits and recharge

### Common User Issues

| Problem | Solution |
|---------|----------|
| **Card not recognized** | Try different card, check if registered in system, clean reader antenna |
| **LCD shows wrong balance** | Press **2** to refresh from server, wait 2 seconds |
| **Keypad button not working** | Try pressing firmly, check if key is stuck, restart system |
| **Order won't process** | Check available balance, verify menu has items, try again |
| **Lost connection to WiFi** | Restart ESP module, check WiFi signal strength, verify credentials |
| **System freezes during transaction** | Press reset button on Arduino, restart ESP-01 |

---

## API Reference (For Developers)

If you want to extend this system or build a mobile app to integrate with it:

### REST API Endpoints (ESP Web Server)

```
GET  /status          → System status and online users
GET  /menu            → All menu items in JSON format
GET  /users           → List of all registered users
GET  /orders          → Recent orders
POST /order/place     → Place a new order
GET  /analytics       → Sales data for dashboard
```

### Serial Protocol (Arduino ↔ ESP)

All communication is synchronous with 5-second timeouts:

**Step 1: Card Scan → Authentication Request**
```
Arduino: UID:A1B2C3D4E5F6
ESP: VALID,John Doe,500.00,150.00,1000.00
    (or) INVALID
```

**Step 2: Menu Request**
```
Arduino: MENU
ESP: ITEM,A1,Dosa,80.00,45
    ITEM,A2,Idli,60.00,30
    ITEM,A3,Coffee,30.00,100
    MENU_END
```

**Step 3: User Online Notification**
```
Arduino: ONLINE:A1B2C3D4E5F6
Arduino: (periodically sends ONLINE again to keep session alive)
```

**Step 4: Order Placement**
```
Arduino: ORDER_START
         UID:A1B2C3D4E5F6
         ITEM:A1
         QTY:2
         ITEM:A2
         QTY:1
         BALANCE:450.00
         CREDIT_USED:150.00
         ORDER_END

ESP: ORDER_ID:12345
     CONFIRM_TIME:2026-05-18 14:30:45
     KITCHEN_STATUS:PREPARING
```

---

## Maintenance & System Updates

### Regular Maintenance Checklist

**Monthly:**
- [ ] Check RFID reader for dirt/dust buildup - clean with soft cloth
- [ ] Verify all connections are still tight - vibrations can loosen wires
- [ ] Review transaction logs for anomalies
- [ ] Check system logs for errors or warnings

**Quarterly:**
- [ ] Backup EEPROM data from ESP (user list, transaction history)
- [ ] Review and update admin credentials if needed
- [ ] Test all keypad buttons for responsiveness
- [ ] Verify LCD contrast and brightness are adequate
- [ ] Check WiFi signal strength and router placement

**Annually:**
- [ ] Replace electrolytic capacitors if system gets heavy use
- [ ] Check voltage regulators for heat damage
- [ ] Review and optimize database (remove old transaction records if needed)
- [ ] Update firmware if patches are available
- [ ] Perform complete system diagnostic test

### Backup & Data Recovery

**Backup Procedure:**
1. Connect ESP-01 to computer via FTDI adapter
2. Use Arduino IDE serial monitor (115200 baud)
3. Send command: `BACKUP_EEPROM`
4. Save the hex output to a file
5. Repeat this monthly

**Recovery Procedure:**
1. Connect ESP-01 and upload blank sketch
2. Send: `RESTORE_EEPROM` with backed-up hex data
3. System will restore all users, menu items, and settings

### Component Replacement Guide

**If RFID Reader fails:**
- Cost: ~$5-10
- Wires to remove: 7 connections
- Replacement time: 10 minutes
- Code changes: None needed (same SPI protocol)

**If LCD goes bad:**
- Cost: ~$3-5
- Wires to remove: 4 connections
- Replacement time: 5 minutes
- Code change: May need to update I2C address if new module differs

**If Buzzer stops working:**
- Cost: ~$1-2
- Wires to remove: 2 connections
- Replacement time: 2 minutes
- Code changes: None needed

**If Keypad fails:**
- Cost: ~$2-3
- Wires to remove: 8 connections
- Replacement time: 15 minutes
- Code changes: None if rows/cols match original

**If ESP-01 stops connecting to WiFi:**
- Cost: ~$3-5
- Wires to remove: 5 connections
- Replacement time: 15 minutes
- Code changes: Update SSID/Password in new module

---

## Future Enhancement Ideas

Here are some features that could be added to make the system even better:

### Short-term (1-2 weeks):
- [ ] SMS notifications for low stock alerts
- [ ] Mobile app instead of web interface
- [ ] Facial recognition alongside RFID for faster checkout
- [ ] QR code payment support
- [ ] Receipt printing via thermal printer

### Medium-term (1-2 months):
- [ ] Multi-location canteen management (multiple Arduinos → central server)
- [ ] Customer loyalty program (points, discounts)
- [ ] Integration with college/office ID system
- [ ] Real-time kitchen display system (KDS)
- [ ] Advanced inventory management with auto-reorder

### Long-term (3-6 months):
- [ ] Machine learning for demand forecasting
- [ ] Nutritional information tracking
- [ ] Allergen warnings system
- [ ] Integration with payment gateways (Razorpay, PayPal)
- [ ] Dashboard analytics with charts and reports
- [ ] Multi-language support for international canteens

### Technical Debt:
- [ ] Optimize EEPROM usage (currently at 70% capacity)
- [ ] Add encryption for credential storage
- [ ] Implement proper database instead of EEPROM arrays
- [ ] Add unit testing for critical functions
- [ ] Migrate to ESP32 for better performance and memory

---

## License & Credits

This project was developed by **Akash Krishna** as an IoT smart canteen management solution.

**Built with:**
- Arduino Framework
- ESP8266 Platform
- Open-source libraries (MFRC522, LiquidCrystal_I2C, Keypad, ArduinoJson)

**Inspired by:** IoT automation, smart canteen systems, and real-world payment solutions

---

## Support & Contributions

Found a bug? Have an enhancement idea? Want to contribute?

1. **Report Issues:** Create a detailed issue with:
   - What you tried to do
   - What happened instead
   - Error messages (if any)
   - Your hardware setup

2. **Submit Improvements:** Fork the repository and submit a pull request with:
   - Clear description of changes
   - Why this improves the system
   - Any testing you've done

3. **Share Your Builds:** Show us your setup!
   - Photos of your build
   - Any modifications or improvements you made
   - Feedback on the documentation

---

## Version History

**v1.0** (January 2026) - Initial Release
- Basic RFID authentication
- Menu browsing and order placement
- Web admin interface
- Single canteen deployment
- 20 user capacity, 20 menu items

**Future Versions:**
- v1.1 - Mobile app support
- v2.0 - Multi-location support  
- v3.0 - Advanced analytics and AI

---

## Disclaimer

This system is provided as-is for educational and small-scale commercial use. Ensure you comply with:
- Local data protection laws regarding user information
- Payment and financial transaction regulations
- Food safety and hygiene standards
- WiFi spectrum regulations in your country

The developers are not responsible for any financial loss, data breach, or misuse of this system.

---

## Frequently Asked Questions

**Q: Can I use ESP32 instead of ESP-01?**
A: Yes! ESP32 has more memory and processing power. Refer to pinout diagram and adjust serial configuration in code.

**Q: How many concurrent users can the system handle?**
A: Realistically 20-30 users, but the web interface can track ~100+ total users. Performance degrades with more active sessions.

**Q: What if my WiFi disconnects?**
A: Arduino continues working in offline mode (cached user data). ESP automatically reconnects when WiFi returns. Orders are queued and sent when connection is restored.

**Q: Can I add more menu items?**
A: Maximum is 20 in current configuration due to EEPROM limitations. With external EEPROM, you can have unlimited items.

**Q: How do I reset everything to factory defaults?**
A: Connect ESP via USB, send command `FACTORY_RESET` through serial. This erases all user data and settings.

**Q: Can this work with Android/iOS instead of web?**
A: The current implementation is web-based, but you could build a native app that communicates via the REST API endpoints.

**Q: How secure is the WiFi communication?**
A: Currently there's no encryption (proof-of-concept setup). For production, add SSL/TLS certificates and API authentication.

---

## Final Notes

Thank you for choosing the Smart Canteen Management System! This documentation should cover 95% of your setup and troubleshooting needs. If you encounter issues not covered here, refer to the individual code comments and the circuit diagrams in the `PCB/` folder.

**Remember:**
- Take your time during assembly - rushing leads to mistakes
- Test each component as you add it
- Don't hesitate to ask for help in electronics forums
- Document any customizations you make
- Share your success with others!

Happy building! 🚀

## Git Quick Commands

After making changes:

```bash
git add .
git commit -m "Update firmware"
git push
```

## Author

Akash Krishna
