# SafeRoute AI: Emergency Evacuation & Offline Mapping

SafeRoute is a Python-based simulation prototype for a next-generation emergency evacuation application. It demonstrates how to route users to safety in real-time during a fire, even when GPS and Wi-Fi fail, by relying on phone sensors and dynamic pathfinding.

## 🚀 Key Features

* **Dynamic Pathfinding (D* Lite):** Unlike static maps, the system constantly recalculates the safest route. If a fire blocks a main door, the algorithm instantly reroutes the user to an emergency window or secondary exit.
* **Offline Mapping (PDR):** Simulates Pedestrian Dead Reckoning (PDR). By using the phone's built-in Accelerometer and Gyroscope, the app tracks the user's steps and heading without needing a GPS signal indoors.
* **Turn-by-Turn Navigation:** Calculates look-ahead segments to provide clear instructions (e.g., "Go UP for 10m, Then Turn LEFT").
* **IoT Sensor Integration:** Simulates a network of building smoke detectors that feed hazard data into the navigation grid.
* **Interactive Command Dashboard:** Built with Streamlit, providing a real-time visual telemetry interface of the user's escape route.

## 📁 Project Structure

The project is heavily modularized for scalability:

* `main.py`: The Streamlit GUI and visualization engine.
* `simulation.py`: The world controller (generates the college layout, spawns crowds, spreads fire).
* `algorithms.py`: The D* Lite AI pathfinding algorithm and Node data structures.
* `sensors.py`: The simulated hardware layer (PDR accelerometer/gyro physics and Haptic feedback logic).
* `layout.py`: Handles saving and loading the floor plan to local JSON files.

## 🛠️ Installation & Setup

1. **Prerequisites:** Ensure you have Python 3.8 or higher installed on your machine.
2. **Clone the Repository:** Place all 5 `.py` files inside a single folder (e.g., `Evac_Project`).
3. **Install Dependencies:** Open your terminal, navigate to the folder, and run:
   ```bash
   pip install -r requirements.txt