# PCB Project: 555 Timer Blinking LEDs

This project was completed as part of a **PCB Design Course Hands-on Project**.  
The task was to design, fabricate, assemble, and test a PCB using the **NE555 Timer IC** to blink two LEDs (Red & Green).

✅ If the LEDs blink → **PASS**  
❌ If they do not blink → **FAIL**

---

## 🛠 Project Components
- **IC**: NE555 Timer  
- **Resistors**:  
  - 1 kΩ  
  - 100 kΩ  
  - 2 × 330 Ω  
- **Capacitor**: 10 µF  
- **Connector**: For power input  
- **Power Supply**: 2 × 18650 Li-ion cells (7.4V)  
- **LEDs**: 5 mm Red & Green  

---

## 📐 Circuit Schematic
The circuit was designed based on the NE555 timer in astable mode.  
See the [schematic/](schematic) folder for full step-by-step design.

![Schematic](schematic/schematic.JPG)

---

## 🖥️ PCB Design
The PCB layout was created from the schematic.  
All Gerber files are included in the [gerber/](gerber) folder.

![PCB Layout](schematic/step2.JPG)

---

## 📦 Gerber Files
The complete Gerber files are provided so anyone can manufacture this PCB.  
- [View Gerbers](gerber/)

---

## 🔧 Assembly & Testing
1. Fabricate the PCB  
2. Solder the components in place  
3. Connect the 7.4V power supply (2×18650 cells)  
4. Verify that the LEDs blink alternately  

![Assembled PCB](photos/assembled_pcb_font.jpg)

---

## 📊 Results
- The Red & Green LEDs blink successfully → **PASS ✅**

---

## 📜 License
This project is released under the [MIT License](LICENSE).  
Feel free to use and modify it.

---
