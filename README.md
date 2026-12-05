# 33/11 kV Grid Substation Control and Monitoring (LabVIEW)

A simulated SCADA HMI for a 33/11 kV grid substation with two 33 kV incomers, two 33/11 kV transformers and ten 11 kV outgoing feeders. Operators log in, switch breakers and transformer fans from a dynamic single-line diagram, and watch three-phase measurements, alarms and trends.

![Front panel](docs/images/front-panel.png)

## Architecture

A hybrid event-driven and parallel-loop design:

- **Event structures** for operator commands: login and the header, and equipment control from the single-line diagram (SLD)
- **Parallel while loops** for continuous work: simulation and measurements, alarms and system status, validation, trends, history and export
- **Functional Global Variables** (`FGVs/`) hold the Equipment, Measurement, Alarm, Login and Overview state. Each command is a read-modify-write transaction on its FGV.
- **A dedicated indicator-update loop** reads the FGVs and refreshes the front panel, so the display logic never changes the control or simulation logic

## Features

- User login with roles (`G_Login` FGV and `User_details` typedef)
- Breaker open and close commands and transformer fan control, with live SLD colouring
- Three-phase voltage and current generation with RMS, power and frequency
- Alarm severity levels, active alarm count, acknowledgement and history
- Trends and a measurement history with data logging and export

## Layout

```
Main.vi            top-level HMI
FGVs/              Alarm, Equipment, G_Login, Measurement, Overview
Type defs/         Command, Command Enum, Equip, Measurement, Measurement_State,
                   Alarm_Severity, history, User_details
data logging/      logged data output
LOCK.png           login screen graphic
```

## How to run

Open `Main.vi` in LabVIEW 2021 or newer and run it. No hardware is needed: all measurements are simulated.

![Block diagram](docs/images/block-diagram.png)

---
Developed by **Saad Khan**, Certified LabVIEW Developer.
