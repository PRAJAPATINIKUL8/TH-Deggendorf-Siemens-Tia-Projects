# Cooling control with Siemens TIA Portal V20

Nikul Prajapati , M.Sc. Electrical Engineering and Information Technology (Automation), TH Deggendorf.

## Project description

These simulations use synthetic process signals to compare cooling and emergency-power control strategies. Each case reports offline results and keeps source code private.

## Projects

| No. | Project | Offline result | Simulation |
| --- | --- | --- | --- |
| 01 | [Automatic cooling pump control](01-Automatic-Cooling-Pump-Control/) | Hysteresis reduced the number of starts from 223 to 12 in ten minutes. | [Replay](01-Automatic-Cooling-Pump-Control/replay.gif) |
| 02 | [Dual pump failover](02-Dual-Pump-Automatic-Failover-System/) | The backup pump established flow 2.6 s after the initial request. | [Replay](02-Dual-Pump-Automatic-Failover-System/replay.gif) |
| 03 | [Server rack temperature control](03-Intelligent-Server-Rack-Temperature-Control/) | Staged cooling reduced peak temperature from 38.17 °C to 33.01 °C. | [Replay](03-Intelligent-Server-Rack-Temperature-Control/replay.gif) |
| 04 | [Cooling water leakage detection](04-Cooling-Water-Leakage-Detection/) | Flow-imbalance alarm at 64 s in the standard case and 65 s under stress; transient rejected. | [Replay](04-Cooling-Water-Leakage-Detection/replay.gif) · [Dashboard](04-Cooling-Water-Leakage-Detection/dashboard.png) |
| 05 | [Automatic chiller sequencing](05-Automatic-Chiller-Sequencing-System/) | Stress replay measured 65 kW peak and 985 kW·s cumulative unmet load. | [Replay](05-Automatic-Chiller-Sequencing-System/replay.gif) · [Dashboard](05-Automatic-Chiller-Sequencing-System/dashboard.png) |
| 06 | [Liquid cooling flow and pressure control](06-Liquid-Cooling-Flow-and-Pressure-Control/) | Coordinated control measured 1,579 L/min·s cumulative unmet flow and 2.928 bar mean pressure. | [Replay](06-Liquid-Cooling-Flow-and-Pressure-Control/replay.gif) · [Dashboard](06-Liquid-Cooling-Flow-and-Pressure-Control/dashboard.png) |
| 07 | [UPS and emergency power management](07-UPS-and-Emergency-Power-Management/) | Stress replay measured 88% minimum battery, 130 kW·s cumulative unserved load, and zero source-exclusivity violations. | [Replay](07-UPS-and-Emergency-Power-Management/replay.gif) · [Dashboard](07-UPS-and-Emergency-Power-Management/dashboard.png) |
| 08 | [PID-based data centre cooling](08-PID-Based-Data-Centre-Cooling/) | PID stress replay measured 24.70 °C peak, 0.70 °C overshoot, and a 10 s settling marker. | [Replay](08-PID-Based-Data-Centre-Cooling/replay.gif) · [Dashboard](08-PID-Based-Data-Centre-Cooling/dashboard.png) |

The public folders contain only case-study summaries and watermarked previews. Source code and tests remain private.

## Testing and limitations

Offline tests passed. STEP 7 V20 compilation and S7-PLCSIM testing remain pending. Results describe synthetic virtual equipment.

## Use of AI

AI tools helped edit this README and check the offline reference model.

Nikul Prajapati , M.Sc. Electrical Engineering and Information Technology (Automation), TH Deggendorf.
