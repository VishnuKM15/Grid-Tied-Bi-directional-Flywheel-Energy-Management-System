# Grid-Tied Bi-directional Flywheel Energy Management System

## A MATLAB/Simulink Implementation for Synthetic Inertia Support in Low-Inertia Power Grids

---

## What Is This Project About?

This project demonstrates how a flywheel energy storage system can help stabilize power grids that are increasingly dominated by renewable energy sources like solar and wind.

### The Problem We Are Solving

Traditional power plants use large rotating generators that naturally provide inertia to the power grid. This inertia acts like a shock absorber, helping the grid resist sudden frequency changes. When a power plant trips or a large load turns on, this inertia gives grid operators precious seconds to respond.

But here is the challenge: renewable energy sources connect to the grid through power electronics, not rotating machinery. As we install more solar and wind, we are removing the traditional inertia from the grid. The result? Faster frequency changes, more instability, and higher risk of blackouts.

### Our Solution

We are using a flywheel energy storage system to create "synthetic inertia." A flywheel is basically a spinning mass that stores kinetic energy. When the grid needs support, the flywheel can instantly absorb or release power, mimicking the behavior of traditional generators. Think of it as adding a virtual spinning mass to a grid that has lost its physical spinning mass.

---

## Key Features

- **Bidirectional Power Flow**: The system can both absorb and supply power to the grid
- **Synthetic Inertia Support**: Provides fast frequency response to stabilize low-inertia grids
- **Constant Power Control**: Maintains constant power charging and discharging regardless of flywheel speed
- **Unity Power Factor Operation**: Grid side operates at unity power factor for maximum efficiency
- **Stable DC Link Voltage**: Robust voltage regulation at 700V DC
- **Three Operating Modes**: Charging, Coasting, and Discharging

---

## System Overview

The system uses a back-to-back voltage source converter configuration with a 700V DC link capacitor acting as a buffer. The grid side converter maintains DC link voltage and unity power factor, while the machine side converter controls the permanent magnet synchronous motor coupled to the flywheel mass.

### Main Components

1. **Grid Side Converter (GSC)**: Active front end rectifier with Voltage Oriented Control
2. **DC Link Capacitor**: 700V buffer between grid and machine sides
3. **Machine Side Converter (MSC)**: Controls the PMSM with Field Oriented Control
4. **Permanent Magnet Synchronous Motor (PMSM)**: Electromechanical energy converter
5. **Flywheel Inertia**: Rotating mass for kinetic energy storage
6. **Energy Management System (EMS)**: Supervisory control for power balancing

---

## Mathematical Foundation

### Flywheel Energy Storage

The flywheel stores kinetic energy based on its rotational speed:

```
E = (1/2) * J * omega^2
```

Where:
- E = stored energy (Joules)
- J = moment of inertia (kg·m²)
- omega = angular velocity (rad/s)

The power exchange is:

```
P = J * omega * (domega/dt)
```

### Motor Control

The PMSM is controlled in the dq reference frame. For surface-mounted PMSM, we set id = 0 for maximum torque per ampere:

```
Te = (3/2) * p * lambda_m * iq
```

Where:
- Te = electromagnetic torque
- p = pole pairs
- lambda_m = permanent magnet flux linkage
- iq = quadrature axis current

### DC Link Dynamics

```
C * (dVdc/dt) = (Pgrid - Pmotor) / Vdc
```

This ensures power balance between grid and machine sides.

---

## Control Strategy

### Grid Side Control (Voltage Oriented Control)

The grid side converter uses Voltage Oriented Control in a synchronously rotating reference frame. The d-axis aligns with the grid voltage vector. An outer PI controller regulates the DC link voltage and generates the d-axis current reference. The q-axis current reference is set to zero for unity power factor operation.

### Machine Side Control (Field Oriented Control)

The machine side converter uses Field Oriented Control with id = 0 for maximum torque per ampere. The EMS provides the iq reference based on the power imbalance. The torque is directly proportional to iq.

### Energy Management System

The EMS is the brain of the system. It calculates the power error between required and actual power, then generates the appropriate iq reference:

```
P_error = P_required - P_motor
iq_ref = K * P_error
```

The system has built-in safeguards:
- Speed threshold prevents division by zero at standstill
- Current clamping limits torque to 25A during low-speed operation
- Smooth transition from constant torque to constant power mode

---

## Operating Modes

### Charging Mode
The flywheel absorbs power from the grid and accelerates. The machine operates as a motor. Power flows from grid to flywheel.

### Coasting Mode
No power exchange. The flywheel maintains constant speed. Both converters are idle. Friction losses are assumed zero in the ideal model.

### Discharging Mode
The flywheel releases stored energy back to the grid. The machine operates as a generator. Power flows from flywheel to grid.

---

## Simulation Results

The system was simulated in MATLAB/Simulink over 4 seconds with three distinct operating intervals:

### Power Exchange
- **Charging (1-2s)**: Mechanical power reaches 3000W constant power
- **Coasting (2-3s)**: Zero power exchange, speed maintained at 220 rad/s
- **Discharging (3-4s)**: Power flows from flywheel to grid at -3000W

### Flywheel Characteristics
- Torque decreases as speed increases during charging (constant power operation)
- Torque reverses during discharging
- Speed remains constant during coasting, confirming no losses

### Electrical Performance
- DC link voltage maintained stable at 700V with minimal ripple
- Unity power factor achieved with id close to zero
- Three-phase currents show smooth transitions between modes

---

## How to Run the Simulation

### Prerequisites
- MATLAB R2020b or later
- Simulink
- Simscape Electrical
- Simscape Power Systems

### Steps

1. Clone this repository to your local machine
2. Open MATLAB and navigate to the project folder
3. Open the main Simulink model file
4. Run the simulation (typically 4 seconds duration)
5. View results using the provided scopes and workspace variables

### Key Parameters to Explore

- **J (Moment of Inertia)**: Try values between 0.05 and 30 kg·m²
- **DC Link Voltage**: 700V nominal
- **Switching Frequency**: 10 kHz
- **Power Setpoints**: Adjust for different charging/discharging rates


## Future Extensions

Here are some exciting directions for future work:

1. **Advanced Control**: Implement neural networks or reinforcement learning for adaptive synthetic inertia response

2. **Grid-Forming Capability**: Integrate with grid-forming converters for islanded operation

3. **Hardware Implementation**: Build a physical prototype for real-world testing

4. **Hybrid Systems**: Combine flywheels with batteries or supercapacitors for optimal energy and power density

5. **Quantitative Analysis**: Study specific metrics like Rate of Change of Frequency (RoCoF) and system damping improvements

6. **Large Scale Integration**: Test in multi-machine power system models with high renewable penetration

---

## References

Key papers that inspired this work:

1. He, Y., Zhang, Y., & Wang, Z. (2024). Analysis and control of frequency stability in low-inertia power systems: A review. IEEE/CAA Journal of Automatica Sinica.

2. Song, Y., Liu, H., & Wang, J. (2023). Review of low inertia in power systems caused by renewable integration. Energies.

3. Khan, M. A., Ahmad, S., & Khan, R. (2024). Grid-forming control for low-inertia power systems. Heliyon.

4. Makolo, P., Liang, J., & Wang, X. (2024). Flexible synthetic inertia optimization in modern power systems. Inventions.

5. Shobug, M., Al-Masri, A., & Bevrani, H. (2024). Virtual inertia control for power electronics integrated systems. Energies.

6. Luo, X., Wang, J., Dooner, M., & Clarke, J. (2015). Overview of current development in electrical energy storage technologies. Applied Energy.

7. Rashid, M., & Salam, Z. (2024). Controlling the variable inertia of flywheel: A scientific review. Alexandria Journal of Electrical Engineering.

---

## Acknowledgments

This work was conducted at Amrita School of Engineering, Coimbatore, Amrita Vishwa Vidyapeetham, India. The authors acknowledge the support and resources provided by the Department of Electrical and Electronics Engineering.

---

## License

This project is shared for academic and research purposes. Please cite the original paper if you use this work in your research.

---

## Contact

For questions, suggestions, or collaborations:

- **Shivani K C**: cb.en.u4eee23139@cb.students.amrita.edu
- **Vishnu K Mahesh**: cb.en.u4eee23145@cb.students.amrita.edu
- **Namitha Madhu**: cb.en.u4eee23149@cb.students.amrita.edu
- **Mohanrajan S R** (Supervisor): sr_mohanrajan@cb.amrita.edu

---

## Citation

If you find this work useful, please cite:

```
Shivani KC, Vishnu K Mahesh, Namitha Madhu,S R Mohanrajan. (2026). 
Grid-Tied Bi-directional Flywheel Energy Management System. 
Amrita School of Engineering, Coimbatore.
```

---

## Final Thoughts

Flywheel energy storage systems represent a elegant solution to one of modern power systems' most pressing challenges. As we transition to renewable energy, maintaining grid stability becomes critical. This project demonstrates that synthetic inertia from flywheels can effectively bridge the gap, providing the fast response needed to keep our lights on and industries running.

The beauty of this approach is its simplicity: store energy in a spinning mass, control it with smart electronics, and release it exactly when needed. No complex chemistry, no degradation over thousands of cycles, just pure mechanical energy storage ready to respond in milliseconds.

We hope this implementation helps researchers and engineers explore the potential of flywheel systems for grid stability applications. Feel free to experiment with the parameters, extend the control strategies, and adapt the system to your specific needs.