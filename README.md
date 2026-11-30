<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:00b4d8,100:0d1117&height=200&section=header&text=Utkarsh%20Kumar&fontSize=55&fontColor=ffffff&fontAlignY=38&desc=Bare-Metal%20Firmware%20%7C%20RTL%20%2F%20FPGA%20%7C%20RISC-V%20%7C%20Robotics&descAlignY=60&descSize=18&animation=fadeIn" width="100%"/>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=00B4D8&center=true&vCenter=true&width=700&lines=Firmware+at+the+register+level+%E2%9A%99%EF%B8%8F;No+HAL.+Just+the+reference+manual.;RISC-V+%7C+FPGA+%7C+INT8+Accelerators+%F0%9F%A7%A0;ISRO+IRoC-U+2026+Finalist+%F0%9F%9A%80;From+register+to+RTL)](https://git.io/typing-svg)

<br>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/utkarsh-kumar-9380b72aa/)
[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:utkarshverma478@gmail.com)
[![Springer](https://img.shields.io/badge/Publication-Springer-0E6E9E?style=for-the-badge)](https://doi.org/10.1007/s10791-026-10323-6)

</div>

---

## 🧑‍💻 About Me

```verilog
module Utkarsh_Kumar (
  input  wire  curiosity,
  input  wire  coffee,
  output reg   working_silicon
);
  // Final-year ECE @ LNMIIT Jaipur (2023–2027)
  // Bare-metal ARM Cortex-M firmware + Verilog RTL
  // Research Intern @ IIT Patna       — INT8 tensor accelerator on FPGA
  // Research Intern @ IEEE CTSoc MY   — RISC-V MCU (published, Springer)
  // ISRO IRoC-U 2026 Finalist         — Top 20 of 1,500+ teams

  always @(posedge curiosity or posedge coffee) begin
    working_silicon <= firmware | rtl | riscv | robots;
  end

endmodule
```

---

## 🚀 What I'm Building

<div align="center">

| Project | Stack | Status |
|--------|-------|--------|
| ⌚ **FreeRTOS Smartwatch** | STM32 · FreeRTOS · I2C · MAX30100 · Tracealyzer | 🟢 Active |
| 🔁 **Custom STM32 Bootloader** | Bare-metal C · UART · CRC-32 · Python host tool | ✅ Done |
| 🧵 **Preemptive Task Scheduler** | ARM Cortex-M · PendSV · SysTick · MSP/PSP | ✅ Done |
| ⚡ **PRAVAHA INT8 Accelerator** (IIT Patna) | Verilog · Artix-7 · 16×16 MAC array | ✅ Done |
| 🧠 **RISC-V RV32I Microcontroller** | Verilog · CSR · UART · Timer IRQ | ✅ Published |
| 🌊 **Vectored-Thruster ROV** | Raspberry Pi · Pixhawk · ArduSub · YOLO · BlueOS | ✅ Done |

</div>

---

## 🏗️ Project Deep-Dives

<details>
<summary><b>⌚ FreeRTOS Smartwatch</b></summary>
<br>

A real-time wearable where tasks, buses and timing all have to cooperate.

- 🧵 Three prioritized tasks (sensor, RTC, UI) talking via **queues and task notifications**
- 🔒 One **I2C bus shared** between an OLED and a MAX30100, guarded by a **priority-inheritance mutex**
- ❤️ Real-time BPM: 50 ms sampling, **IIR filtering**, adaptive peak detection
- ⏰ Interrupt-driven RTC alarms
- 📈 Scheduler profiled with **Percepio Tracealyzer** over J-Link RTT

</details>

<details>
<summary><b>🔁 Custom STM32 Bootloader</b></summary>
<br>

Register-level UART bootloader. **No HAL.**

- 📦 Custom framed protocol with **hardware CRC-32** validation
- 💾 Sector-level flash driver with **read-back verification**
- 🐍 Python host tool for firmware updates
- 🦘 Vector table relocation, peripheral de-init and **MSP/PC hand-off** to the app at `0x08020000`

</details>

<details>
<summary><b>🧵 Preemptive Task Scheduler</b></summary>
<br>

A round-robin preemptive kernel written from scratch on Cortex-M.

- 🧱 Per-task control blocks with **manual stack-frame initialization**
- 🔀 **MSP/PSP** separation via the CONTROL register
- ⚙️ Context switching in the **PendSV** handler
- ⏱️ **SysTick**-driven blocking/unblocking with an idle-task fallback

</details>

<details>
<summary><b>⚡ PRAVAHA: INT8 Tensor Accelerator (IIT Patna)</b></summary>
<br>

Instruction-programmable edge-AI accelerator on a Xilinx **Artix-7 (XC7A200T)**.

- 🔢 Built around a **16×16 weight-stationary INT8 MAC array**
- 🧩 Integrated **seven independently sequenced instruction programs** across memory, matrix and vector engines
- 🚀 **24.65 µs per image (~40K inferences/s)** on an INT8 MNIST MLP at 100 MHz
- 📄 Co-authored paper under review at **VLSID 2027**

</details>

<details>
<summary><b>🧠 RISC-V (RV32I) Microcontroller</b></summary>
<br>

Single-cycle RV32I processor with custom ISA extensions, designed from scratch in Verilog.

- ✅ All 6 instruction formats: **R, I, S, B, U, J**
- 🔌 Memory-mapped **GPIO, UART and timer** with interrupt support via CSRs
- 📄 Published in **Discover Computing (Springer), vol. 29, 2026**: [doi:10.1007/s10791-026-10323-6](https://doi.org/10.1007/s10791-026-10323-6)

</details>

<details>
<summary><b>🌊 Vectored-Thruster ROV (Robofest Gujarat)</b></summary>
<br>

Underwater robot for the AUV category, Proof-of-Concept round (GUJCOST 2025–26).

- 🎯 **Raspberry Pi + Pixhawk (ArduSub / BlueOS)**, vectored thrusters
- 🕹️ **5-DOF** motion control
- 👁️ **YOLO + OpenCV** gate detection at **15 FPS**

</details>

---

## 🛠️ Tech Stack

<div align="center">

**Languages**

![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![Embedded C](https://img.shields.io/badge/Embedded%20C-00599C?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Verilog](https://img.shields.io/badge/Verilog-orange?style=for-the-badge&logo=v&logoColor=white)

**MCUs & Hardware**

![STM32](https://img.shields.io/badge/STM32-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![FPGA](https://img.shields.io/badge/Xilinx%20FPGA-FF6600?style=for-the-badge&logo=xilinx&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=for-the-badge&logo=raspberry-pi&logoColor=white)
![Pixhawk](https://img.shields.io/badge/Pixhawk-1A1A1A?style=for-the-badge)

**Firmware & RTOS**

![FreeRTOS](https://img.shields.io/badge/FreeRTOS-3BA640?style=for-the-badge)
![STM32CubeIDE](https://img.shields.io/badge/STM32CubeIDE-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white)
![Tracealyzer](https://img.shields.io/badge/Tracealyzer-2D6CDF?style=for-the-badge)

**Tools**

![Vivado](https://img.shields.io/badge/Vivado-FF6600?style=for-the-badge&logo=xilinx&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![ROS 2](https://img.shields.io/badge/ROS%202-22314E?style=for-the-badge&logo=ros&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-27338e?style=for-the-badge&logo=OpenCV&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-0076A8?style=for-the-badge&logo=mathworks&logoColor=white)

</div>

---

## 🏅 Achievements & Roles

```
╔═════════════════════════════════════════════════════════════════════╗
║  🚀  ISRO IRoC-U 2026        →  Finalist (Top 20 of 1,500+ teams)    ║
║  📄  Springer Publication    →  RISC-V MCU, Discover Computing 2026  ║
║  ⚡  IIT Patna               →  Research Intern (Jun–Aug 2026)       ║
║  🔬  IEEE CTSoc Malaysia     →  Research Intern (May–Jul 2025)       ║
║  🌍  Nokia FPGA Hackathon    →  Rank #54 Globally                    ║
║  🌊  Robofest Gujarat        →  PoC Round, AUV Category              ║
║  🤝  Phoenix Robotics Club   →  Coordinator (40+ members)            ║
║  📋  ASME EFX India 2026     →  Management Head                      ║
╚═════════════════════════════════════════════════════════════════════╝
```

---

## 📊 GitHub Stats

<div align="center">

<img height="180em" src="https://github-readme-stats.vercel.app/api?username=utkarsh478&show_icons=true&theme=tokyonight&hide_border=true"/>
<img height="180em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=utkarsh478&layout=compact&theme=tokyonight&hide_border=true&hide=css,html"/>

</div>

---

## 📬 Let's Connect

<div align="center">

*Open to **embedded firmware** and **RTL/FPGA** roles for 2027, full-time or internship.*

*If you're building something close to the metal, let's talk.*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/utkarsh-kumar-9380b72aa/)
[![Email](https://img.shields.io/badge/Email-Say%20Hi-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:utkarshverma478@gmail.com)

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:00b4d8,100:0d1117&height=120&section=footer" width="100%"/>
