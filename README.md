<a href="https://www.linkedin.com/in/trinh-cuong-a653802b4/"><picture><source media="(max-width: 600px)" srcset="assets/banner-mobile.svg"><img src="assets/banner.svg" width="100%" alt="Cuong Trinh Le Chi — Electrical engineering, digital design, circuit simulation, and hardware test"></picture></a>

I’m pursuing an M.S. in Electrical Engineering at the **University of Bridgeport** and seeking a **Summer 2027 semiconductor internship**. [Connect with me on LinkedIn](https://www.linkedin.com/in/trinh-cuong-a653802b4/)

Before graduate school, I spent four years working on automated production lines in Vietnam. When a machine stopped, I needed to know which step failed first. I ask the same question when debugging a processor.

## [5-Stage Pipelined RISC-V Core with Forwarding & Hazard Detection](https://github.com/cuongtrinh1408-rgb/5-Stage-Pipelined-RISC-V-Core-with-Forwarding-Hazard-Detection)

I extended my [single-cycle processor](https://github.com/cuongtrinh1408-rgb/32-bit-Single-Cycle-RISC-V-Processor) into a 32-bit Verilog pipeline that supports 15 RV32I instructions. Across [16 test programs](https://github.com/cuongtrinh1408-rgb/5-Stage-Pipelined-RISC-V-Core-with-Forwarding-Hazard-Detection/blob/main/docs/comparison.csv), forwarding reduced simulated cycles from 1,198 to 981 (**18.1%**) and data stalls from 239 to 22.

**How can a processor get a sum wrong and still finish with every register correct?**

I tested my Python checker by reversing the forwarding priority in a copy of the core. It caught the first mismatch in **cycle 5**, when `ADD` used 9 instead of 13 for both inputs. By cycle 8, both cores had cleared `x2`. A final register check would have missed the error.

<a href="https://github.com/cuongtrinh1408-rgb/5-Stage-Pipelined-RISC-V-Core-with-Forwarding-Hazard-Detection/blob/main/docs/waves/priority.png"><picture><source media="(max-width: 600px)" srcset="assets/forwarding-mobile.svg"><img src="assets/forwarding.svg" width="100%" alt="In cycle 5 the correct core adds 13 and 13 to get 26. The faulty core adds 9 and 9 to get 18. They write the results to x2 in cycle 7 and both clear x2 in cycle 8."></picture></a>

[GTKWave waveform](https://github.com/cuongtrinh1408-rgb/5-Stage-Pipelined-RISC-V-Core-with-Forwarding-Hazard-Detection/blob/main/docs/waves/priority.png) · [Cycle trace](https://github.com/cuongtrinh1408-rgb/5-Stage-Pipelined-RISC-V-Core-with-Forwarding-Hazard-Detection/blob/main/docs/priority.csv) · [Python checker](https://github.com/cuongtrinh1408-rgb/5-Stage-Pipelined-RISC-V-Core-with-Forwarding-Hazard-Detection/blob/main/scripts/check_pipeline.py) · [Yosys formal checks](https://github.com/cuongtrinh1408-rgb/5-Stage-Pipelined-RISC-V-Core-with-Forwarding-Hazard-Detection/blob/main/docs/results.md#formal-checks)

## Circuit simulation and bench testing

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/cuongtrinh1408-rgb/28T-CMOS-Full-Adder"><img width="100%" src="assets/adder.svg" alt="Sum and carry bits for all eight input combinations in ngspice simulation order"></a>
<h3><a href="https://github.com/cuongtrinh1408-rgb/28T-CMOS-Full-Adder">28-transistor CMOS full adder</a></h3>
<p>I designed the circuit in Cadence OrCAD Capture. Sum and carry matched the truth table for all eight input combinations in ngspice and the four I tested in LTspice.</p>
<a href="https://github.com/cuongtrinh1408-rgb/28T-CMOS-Full-Adder/blob/main/docs/schematic.png">Schematic</a> · <a href="https://github.com/cuongtrinh1408-rgb/28T-CMOS-Full-Adder/blob/main/results/ngspice.csv">Simulation data</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/cuongtrinh1408-rgb/Heater-Control-and-Thermal-Testing"><img width="100%" src="assets/heater.svg" alt="The measured heater temperature rises from 32.5 to 42.2 degrees Celsius alongside the fitted response"></a>
<h3><a href="https://github.com/cuongtrinh1408-rgb/Heater-Control-and-Thermal-Testing">24 V heater characterization</a></h3>
<p>I logged 910 temperature readings with an Arduino. Fitting a first-order model in MATLAB gave a time constant of 243.7 s and a root-mean-square error of 0.19 °C.</p>
<a href="https://github.com/cuongtrinh1408-rgb/Heater-Control-and-Thermal-Testing/blob/main/docs/images/bench.jpg">Test bench</a> · <a href="https://github.com/cuongtrinh1408-rgb/Heater-Control-and-Thermal-Testing/blob/main/matlab/identified_result.csv">Measured and fitted data</a>
</td>
</tr>
</table>

## Industrial experience

- **Mabuchi Motor Vietnam** · Electrical Design Engineer<br>I programmed controls for three motor assembly machines and linked a Keyence controller to a Yamaha robot. Operator displays showed the step where the robot stopped.
- **Shiseido Vietnam** · Maintenance Engineer<br>I replaced manual production logs with an Arduino gateway that sent data from seven machines to a SQL database. I also designed and installed an automatic cap feeder.
