# 30V-to-12V-High-Efficiency-DC-DC-Buck-Converter
# 30V to 12V High-Efficiency DC-DC Buck Converter

A hardware-based **30V to 12V DC-DC Buck Converter** designed and developed for efficient DC voltage conversion using **current-mode PWM control**.

## 📌 Project Overview

This project focuses on designing and implementing a **step-down (Buck) converter** that converts a **30V DC input into a regulated 12V DC output**.

The converter uses the **UC3843 current-mode PWM controller** along with power MOSFETs, inductive energy storage, rectification, and an LC output filter to achieve stable voltage conversion with reduced output ripple.

The project includes circuit design, component selection, hardware implementation, PCB/circuit layout, feedback control, and practical hardware testing.

## ⚙️ Specifications

| Parameter             | Value                        |
| --------------------- | ---------------------------- |
| Converter Type        | DC-DC Buck Converter         |
| Input Voltage         | 30V DC                       |
| Output Voltage        | 12V DC                       |
| Control Method        | Current-Mode PWM             |
| PWM Controller        | UC3843                       |
| Main Switching Device | IRFZ44                       |
| Output Filter         | LC Filter                    |
| Feedback              | Closed-Loop Voltage Feedback |
| Application           | DC Power Conversion          |

## 🔧 Major Components

* **UC3843** – Current-mode PWM controller
* **IRFZ44 MOSFET** – Main switching device
* **M2045** – Power rectification component
* **Inductor** – Energy storage and current smoothing
* **Electrolytic Capacitors** – Input and output filtering
* **Resistors** – Feedback, current sensing, and control network
* **LC Filter** – Reduction of output voltage ripple
* **Heat Sink** – Thermal management of power devices

## 🔄 Working Principle

The basic operation of the converter is:

1. A **30V DC input** is supplied to the converter.
2. The **UC3843 PWM controller** generates the switching signal.
3. The PWM signal drives the power MOSFET.
4. The MOSFET switches the input voltage at high frequency.
5. Energy is transferred through the **inductor** during switching.
6. The rectification stage provides the required current path.
7. The **LC filter** smooths the switched waveform.
8. The output capacitor further reduces voltage ripple.
9. A **feedback network** senses the output voltage.
10. The controller adjusts the PWM duty cycle to maintain approximately **12V DC output**.

## 🧮 Basic Buck Converter Relationship

For an ideal Buck converter:

$$
V_{out} = D \times V_{in}
$$

Where:

* \(V_{out}\) = Output voltage
* \(V_{in}\) = Input voltage
* \(D\) = Duty cycle

For a 30V input and 12V output:

$$
D = \frac{V_{out}}{V_{in}}
$$

$$
D = \frac{12}{30} = 0.4
$$

Therefore, the ideal duty cycle is approximately:

**40%**

Practical duty cycle requirements can differ because of MOSFET losses, diode/rectifier losses, inductor resistance, switching losses, and other circuit non-idealities.

## 🛠️ Design & Implementation

The project involved the following stages:

### 1. Circuit Design

Designed the Buck converter power stage and control circuit for 30V-to-12V conversion.

### 2. Component Selection

Selected the MOSFET, PWM controller, inductor, capacitors, resistors, and rectification components according to the required operating conditions.

### 3. PWM Control

Implemented the **UC3843** controller to provide current-mode PWM switching control.

### 4. Feedback Control

Implemented output-voltage feedback to regulate the converter output around the desired 12V level.

### 5. Hardware Implementation

Built the converter circuit on a prototype/perforated board and connected the power components, control circuit, filter, and feedback network.

### 6. Testing & Validation

Tested the prototype to verify voltage conversion, output regulation, switching operation, and overall circuit functionality.

## 📐 Circuit Diagram

The implemented circuit consists of:

**30V DC Input → MOSFET Switching Stage → Inductor/Rectification → LC Filter → 12V DC Output**

![Circuit Diagram](images/circuit-diagram.png)

## 🔩 Hardware Prototype

The physical prototype of the converter is shown below.

![Hardware Prototype](images/hardware-prototype.png)

## 📊 Expected Performance

The converter is designed to provide:

* 30V DC input conversion to approximately 12V DC output
* Stable output voltage regulation
* Reduced output voltage ripple
* Efficient DC-DC power conversion
* Current-mode PWM control
* Practical closed-loop feedback operation
* Improved thermal performance through appropriate power-device heat sinking

## 🚗 Applications

The converter concept can be used in:

* Electric vehicle auxiliary power systems
* Renewable energy systems
* Battery-powered systems
* Industrial automation
* Robotics
* Embedded systems
* DC power supplies
* Low-voltage control systems

## 🎯 Learning Outcomes

Through this project, the following concepts were studied and implemented:

* DC-DC Buck converter operation
* PWM generation
* Current-mode control
* MOSFET switching
* Inductor and capacitor selection
* LC filtering
* Voltage feedback control
* Power electronics hardware design
* Prototype circuit implementation
* Hardware testing and troubleshooting

## 📁 Repository Structure

```text
30V-to-12V-Buck-Converter/
│
├── README.md
│
├── images/
│   ├── hardware-prototype.png
│   └── circuit-diagram.png
│
├── circuit/
│   └── circuit-diagram.png
│
└── documentation/
    └── project-notes.pdf
```

## 🔮 Future Improvements

Possible improvements include:

* Designing a dedicated PCB instead of a prototype board
* Improving thermal management
* Adding input over-voltage protection
* Adding output over-current protection
* Adding short-circuit protection
* Optimizing switching frequency
* Improving efficiency through component optimization
* Performing detailed efficiency and ripple measurements
* Adding digital monitoring of voltage and current

## 👨‍💻 Project Details

**Project:** 30V to 12V High-Efficiency DC-DC Buck Converter
**Duration:** January 2026 – June 2026
**Institution:** MIT World Peace University

## ⭐ Keywords

`DC-DC Converter` `Buck Converter` `Power Electronics` `UC3843` `IRFZ44` `PWM` `MOSFET` `LC Filter` `Voltage Regulation` `Current Mode Control` `Power Supply`
