# Intelligent Server Rack Temperature Control

Nikul Prajapati , M.Sc. Electrical Engineering and Information Technology (Automation), TH Deggendorf.

## Project description

The average rack temperature can hide a hot spot. This simulation compares fan control based on the average with staged cooling based on the hottest valid sensor.

## Simulation results

The upper sensor stopped reporting for 20 s during a two-minute synthetic load test. The replay shows the modelled temperature in that zone even while the controller has no reading.

![Fan activity during the upper sensor outage](replay.gif)

The peak fell from 38.17 °C to 33.01 °C with staged cooling. The fans ran for a combined 61 s longer. The model did not measure electricity use.

[View the dashboard](dashboard.png)

## Testing and limitations

The results come from an offline simulation. The SCL source is private. Compilation in STEP 7 V20 and tests in S7-PLCSIM V20 are pending.

## Use of AI

AI tools helped edit this README.
