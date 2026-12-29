<!-- flight-log-visuals:start -->
<p align="center"><img src="docs/flight-log/flight-log-motion.gif" width="720" alt="Emergency Traffic Simulation — Flight-Log project identity" /></p>
<p align="center"><img src="docs/flight-log/flight-log-workflow.gif" width="720" alt="Documented workflow: Simulate roads → Detect vehicles → Adjust signals" /></p>
<!-- flight-log-visuals:end -->

# Smart Traffic Management System for Emergency Vehicles

An experiment in prioritizing ambulances and fire brigades at traffic signals, using traffic-camera input and SUMO traffic simulation.

---

## Problem Statement

Fixed-time traffic signals cannot easily respond to unexpected events:

- **Accidents**: Delays due to static traffic light cycles.
- **Emergency Vehicles**: Difficulty in creating a clear path for ambulances and fire brigades.

The project explores how signals can adapt to those situations.

---

## Visual Overview

![Traffic Management](https://user-images.githubusercontent.com/51085053/226513245-3f104af9-a346-4aad-b955-46038196ba48.jpg)

![Cellphone Signal](https://user-images.githubusercontent.com/51085053/226513285-d23f7e32-af00-496d-9c0f-a293513d3efc.jpg)

---

## How It Works

The design uses traffic-camera input to monitor traffic flow and adjust the signals for emergency vehicles. SUMO provides the simulation environment.

---

## How to Run

1. **Install SUMO**: Download and install the SUMO (Simulation of Urban MObility) traffic simulation tool.
2. **Update System Path**: Add SUMO to your system's environment variables.
3. **Run the Project**:
   ```bash
   python func.py
   ```
