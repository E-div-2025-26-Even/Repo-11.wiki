# 7.1 MOTOR AND POWER DISTRIBUTION SELECTION 

---

## DC GEAR MOTOR SELECTION (100 RPM)

Mass of robot (approx.)  
= 3 kg  

W = mg = 3 × 9.81 = 29.43 N  

Coefficient of friction  
μ = 0.1  

Net force required  
F = μW = 0.1 × 29.43 = 2.94 N  

Wheel radius  
r = 0.03 m  

Torque required  
T = F × r = 2.94 × 0.03 = 0.0882 N·m  

T = 0.9 kg·cm  

Factor of Safety (FOS = 3)  
T_final = 0.9 × 3 = 2.7 kg·cm  

---

### MOTOR SELECTION

Required torque = 2.7 kg·cm  

Selected motor:  
- 100 RPM DC geared motor (×4)  
- Torque rating = 3–5 kg·cm  

---

## POWER DISTRIBUTION / ADAPTER SELECTION

---

## MICROCONTROLLER POWER (USB)

V = 5V  
I = 0.5A  

P = VI = 5 × 0.5 = 2.5W  

Selected:  
- USB from laptop (5V regulated supply)

---

## DC MOTOR POWER (8.4V BATTERY)

Motor operating range = 6V – 12V  
Battery used = 8.4V rechargeable pack  

Per motor current = 0.6A  

Itotal = 4 × 0.6 = 2.4A  

P = VI = 8.4 × 2.4 = 20.16W  

Selected:  
- 8.4V rechargeable battery pack  

---

## WATER PUMP POWER SYSTEM

Pump rating = 9V DC pump  
Power supply used = 5V AC–DC adapter (SMPS)  

Vcontrol = 5V DC  

Pump operated using relay/transistor switching circuit  

---

### Reason for selection
- 5V adapter provides regulated DC output  
- Used as trigger/control supply  
- Ensures isolation between control and pump power circuit  
- Pump operates using separate 9V DC supply line  

---

## POWER ARCHITECTURE

- USB (5V) → Microcontroller (control system)  
- 8.4V Battery → DC Geared Motors (mobility system)  
- 9V Supply → Water Pump (firefighting system)  
- 5V Adapter → Trigger / control circuit  

---

## FINAL COMPONENT SELECTION

- DC Gear Motor: 100 RPM (×4)  
- Battery: 8.4V rechargeable pack  
- Microcontroller: Arduino (USB powered)  
- Water Pump: 9V DC pump  
- Control Supply: 5V AC–DC adapter (trigger circuit)  

---

## CONCLUSION

The motor sizing calculation shows that each DC geared motor requires approximately 2.7 kg·cm torque, hence a 100 RPM DC geared motor (×4) is selected.

The power distribution system is designed as:
- USB provides 5V control power for microcontroller  
- 8.4V battery supplies drive motors  
- 9V supply operates water pump system  
- 5V adapter is used for safe triggering and control isolation  

This ensures efficient, safe, and stable operation of the firefighting robot with proper separation of power domains.