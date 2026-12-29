# Cooling Water Leakage Detection

Nikul Prajapati , M.Sc. Electrical Engineering and Information Technology (Automation), TH Deggendorf.

## Project description

This case study evaluates a simulated cooling loop with a supply-flow and return-flow measurement. A flow-imbalance detector is compared with a slower independent virtual leak sensor. The public files are offline renders from synthetic data.

## Result

The flow detector alarmed at 64 s in the standard sustained-leak case and 65 s under stress. The virtual sensor alarmed at 69 s and 72 s. A two-second transient stayed below the confirmation threshold and produced no alarm.

![Cooling-water leakage detection replay](replay.gif)

[Open the dashboard](dashboard.png)

## Testing and limitations

The animation and dashboard were generated from a deterministic offline reference model. Native STEP 7 V20 compilation and S7-PLCSIM V20 execution remain pending. The public repository contains only this summary and watermarked previews. Source code, raw traces and detailed tests are private.

## Use of AI

AI tools assisted with the project design, code review and documentation. The offline tests and renders were executed locally.

Nikul Prajapati , M.Sc. Electrical Engineering and Information Technology (Automation), TH Deggendorf.
