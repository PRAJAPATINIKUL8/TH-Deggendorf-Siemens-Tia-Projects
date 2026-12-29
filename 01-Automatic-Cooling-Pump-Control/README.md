# Automatic Cooling Pump Control

Nikul Prajapati , M.Sc. Electrical Engineering and Information Technology (Automation), TH Deggendorf.

## Project description

A noisy temperature signal can start and stop a cooling pump repeatedly near the switching point. This simulation compares one switching threshold with separate start and stop thresholds (hysteresis).

## Simulation results

The model uses ten minutes of synthetic water temperature readings. Both controllers ran the pump for 294 s. The single threshold produced 223 start commands. Hysteresis reduced that count to 12, while the peak temperature rose from 30.24 °C to 30.49 °C. Both runs ended at 29.86 °C.

![Pump starts, runtime and water temperature](replay.gif)

The model counts start commands. A real drive may enforce a minimum runtime. Fewer starts alone do not establish an energy saving.

[View the dashboard](dashboard.png)

## Testing and limitations

The results come from an offline simulation. The SCL source is private. Compilation in STEP 7 V20 and tests in S7-PLCSIM V20 are pending.

## Use of AI

AI tools helped edit this README.
