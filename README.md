# 0–9 Seven-Segment Counter (NE555 + CD4511)

<!-- Drag and drop your breadboard circuit photo on the line below -->

<img width="4032" height="3024" alt="IMG_6932" src="https://github.com/user-attachments/assets/fc4b5f55-9a11-4c30-9026-c9a628205fc0" />

---

## About the Project
This breadboard digital counter circuit was built as a **recruitment task for RoboCET**, the robotics club of the **College of Engineering Trivandrum**. It continuously counts from **1 to 9, then 0**, and repeats the cycle on a **7-segment display**.

---

## Circuit Architecture (3-IC Setup)
- **NE555 Timer:** Generates the clock pulse that drives the counting speed.
- **Decade Counter IC:** Increments the count on each clock pulse (1 → 9 → 0, repeating). *(Commonly a BCD counter such as CD4029/CD4518 or 74LS90/7490—or CD4017 depending on the build.)*
- **CD4511:** BCD-to-7-segment latch/decoder/driver IC that converts the count into signals to drive the 7-segment display.

---

## Challenges & Troubleshooting
- **Noise Isolation Across Breadboards:** Initially, I placed all three ICs on a single long breadboard. Due to electrical noise on the shared board, the output wasn't working reliably. Moving the entire **NE555 clock circuit** onto a separate small breadboard resolved the noise issue and gave a stable, clean count.
- **Switch Debouncing:** To handle mechanical bounce on the control switch, I used a **latch switch** and adjusted the setup to reduce false triggering.
- **Timing Adjustment:** Varied the **capacitor values** in the NE555 circuit to experiment with and adjust the counting speed/timing.
