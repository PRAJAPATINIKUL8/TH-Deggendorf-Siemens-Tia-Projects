# Cooling control with Siemens TIA Portal V20

Nikul Prajapati , M.Sc. Electrical Engineering and Information Technology (Automation), TH Deggendorf.

## Project description

These simulations use synthetic temperature and flow readings to test pump, fan, leakage, and chiller controls. Each case reports the observed offline result and keeps source code private.

## Projects

| No. | Project | Offline result | Simulation |
| --- | --- | --- | --- |
| 01 | [Automatic cooling pump control](01-Automatic-Cooling-Pump-Control/) | Hysteresis reduced the number of starts from 223 to 12 in ten minutes. | [Replay](01-Automatic-Cooling-Pump-Control/replay.gif) |
| 02 | [Dual pump failover](02-Dual-Pump-Automatic-Failover-System/) | The backup pump established flow 2.6 s after the initial request. | [Replay](02-Dual-Pump-Automatic-Failover-System/replay.gif) |
| 03 | [Server rack temperature control](03-Intelligent-Server-Rack-Temperature-Control/) | Staged cooling reduced the peak temperature from 38.17 °C to 33.01 °C. | [Replay](03-Intelligent-Server-Rack-Temperature-Control/replay.gif) |
| 04 | [Cooling water leakage detection](04-Cooling-Water-Leakage-Detection/) | Flow-imbalance alarm at 64 s in the standard case and 65 s under stress; two-second transient produced no alarm. | [Replay](04-Cooling-Water-Leakage-Detection/replay.gif) · [Dashboard](04-Cooling-Water-Leakage-Detection/dashboard.png) |
| 05 | [Automatic chiller sequencing](05-Automatic-Chiller-Sequencing-System/) | Minimum run/off times reduced cycling. Stress replay measured 65 kW peak and 985 kW·s cumulative unmet load. | [Replay](05-Automatic-Chiller-Sequencing-System/replay.gif) · [Dashboard](05-Automatic-Chiller-Sequencing-System/dashboard.png) |

Open a project for its dashboard and test conditions. The SCL files and test scripts are private.

## Testing and limitations

The offline tests passed. STEP 7 V20 compilation and S7-PLCSIM V20 testing are still pending. The results describe simulated equipment and synthetic data.

## Use of AI

AI tools helped edit this README and check the offline reference model.

Nikul Prajapati , M.Sc. Electrical Engineering and Information Technology (Automation), TH Deggendorf.
