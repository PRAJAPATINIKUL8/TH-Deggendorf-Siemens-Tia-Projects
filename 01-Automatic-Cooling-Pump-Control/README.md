# 01 · Automatic Cooling Pump Control

**Can a cooling pump start less often without running longer?** In a ten-minute simulation with noisy temperature readings, the pump started **12 times with hysteresis**, compared with **223 starts** using a single threshold. Both ran for **294 seconds**.

![Animated comparison of start counts, runtime and water temperature](replay.gif)

The tradeoff was a higher peak water temperature, from 30.24 °C to 30.49 °C. Both loops finished at 29.86 °C. The reduction in starts does not establish an energy saving.

[Open the final dashboard](dashboard.png)

These previews show an offline model with synthetic data. Starts count simulated commands. A real drive's response and minimum run times could change the result. Siemens TIA Portal V20 compilation and S7-PLCSIM validation are pending.

Nikul Prajapati , M.Sc. Electrical Engineering and Information Technology (Automation), TH Deggendorf.
