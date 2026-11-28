# Siemens Water Tank Pumping Station PLC Project

Industrial automation project developed using Siemens TIA Portal for a fully automated water tank pumping station with HMI visualization, alarms, manual/auto operation, and pump control logic.

---

## Project Overview

This project simulates a real industrial water tank system where two pumps manage filling and draining operations automatically based on tank level conditions.

The system includes:

- Automatic filling cycle  
- Automatic draining cycle  
- Manual pump control  
- Auto / Manual mode selection  
- Duty pump selection logic  
- Overflow protection  
- Dry-run protection  
- Pump fault detection  
- Alarm management system  
- HMI monitoring and control  
- Diagnostics page  
- Maintenance page  

---

## Hardware / Software Used

- Siemens TIA Portal V20  
- Siemens S7-1200 PLC  
- Siemens KTP HMI  
- PLCSIM V20 Simulation  

---

## System Logic

### Automatic Fill Sequence

- System starts in AUTO mode  
- Pump 1 fills tank from 0% to 100%  
- High level detected at 75%  
- Overflow alarm triggers at 100%  
- Fill command stops automatically  

### Drain Sequence

- After reset, system switches to drain mode  
- Pump 2 drains tank from 100% to 75%  
- Drain command stops automatically  

### Manual Mode

Operator can:

- Start Pump 1 manually  
- Start Pump 2 manually  
- Stop each pump individually  
- Reset alarms directly from HMI  

---

## Implemented Protections

- Overflow Alarm  
- Dry Run Alarm  
- Pump 1 Fault Alarm  
- Pump 2 Fault Alarm  
- Emergency Stop  
- Interlocks between manual and auto mode  

---

## HMI Screens

- Overview Screen  
- Manual Control Screen  
- Alarm Screen  
- Diagnostics Screen  
- Maintenance Screen  

---

## Skills Demonstrated

- PLC Programming (Ladder Logic)  
- Industrial Automation Design  
- HMI Development  
- Alarm Handling  
- Interlock Logic  
- Troubleshooting Logic  
- Industrial Process Control  
- Siemens PLC Programming  

---

## Future Improvements

- SCADA Integration  
- VFD Motor Control  
- PID Level Control  
- Modbus / Profinet Communication  
- Historical Alarm Logging  

---

## Author

**Dimitris Efraimidis**  
Electrical & Automation Engineer  
PLC / Industrial Automation Portfolio
## Screenshots

### Main Overview - Auto Mode
![Main Overview](Overview_Auto.png)

---

### Manual Mode
![Manual Mode](Manual_Mode.png)

---

### Overflow Alarm
![Overflow Alarm](Overflow_alarm.png)

---

### Dry Run Alarm
![Dry Run Alarm](Dry_run_alarm.png)

---

### Alarm Page
![Alarm Page](Alarm%20Page.png)

---

### Diagnostics Page
![Diagnostics](Diagnostics.png)

---

### Ladder Logic 1
![Ladder Logic 1](Ladder-logic1.png)

---

### Ladder Logic 2
![Ladder Logic 2](Ladder-logic2.png)

---

### Ladder Logic 3
![Ladder Logic 3](Ladder-logic3.png)
"# PLC-Based-Automated-Water-Pumping-Station-with-Pump-Management-Protection" 
