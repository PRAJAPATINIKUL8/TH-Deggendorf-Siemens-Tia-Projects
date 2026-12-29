# Cooling control with Siemens TIA Portal V20

Nikul Prajapati , M.Sc. Electrical Engineering and Information Technology (Automation), TH Deggendorf.

## Project description

These simulations use synthetic temperature and flow readings to test pump and fan controls. The first model shows why the switching rule matters. With a noisy temperature signal, both controllers ran the pump for 294 seconds, but one started it far more often.

## Projects

| No. | Project | Offline result | Simulation |
| --- | --- | --- | --- |
| 01 | [Automatic cooling pump control](01-Automatic-Cooling-Pump-Control/) | Hysteresis reduced the number of starts from 223 to 12 in ten minutes. | [Replay](01-Automatic-Cooling-Pump-Control/replay.gif) |
| 02 | [Dual pump failover](02-Dual-Pump-Automatic-Failover-System/) | The backup pump established flow 2.6 s after the initial request. | [Replay](02-Dual-Pump-Automatic-Failover-System/replay.gif) |
| 03 | [Server rack temperature control](03-Intelligent-Server-Rack-Temperature-Control/) | Staged cooling reduced the peak temperature from 38.17 °C to 33.01 °C. | [Replay](03-Intelligent-Server-Rack-Temperature-Control/replay.gif) |
| 04 | [Cooling water leakage detection](04-Cooling-Water-Leakage-Detection/) | Flow-imbalance alarm at 64 s in the standard case and 65 s under stress; two-second transient produced no alarm. | [Replay](04-Cooling-Water-Leakage-Detection/replay.gif) · [Dashboard](04-Cooling-Water-Leakage-Detection/dashboard.png) |

Open a project for its dashboard and test conditions. The SCL files and test scripts are private.

## Testing and limitations

The offline tests passed. STEP 7 V20 compilation and S7-PLCSIM V20 testing are still pending. The results describe simulated equipment.

## Use of AI

AI tools helped edit this README.
