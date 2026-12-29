# Dual Pump Automatic Failover System

Nikul Prajapati , M.Sc. Electrical Engineering and Information Technology (Automation), TH Deggendorf.

## Project description

A start command alone cannot confirm that a pump is delivering water. This simulation compares a single pump with a pair of pumps that can transfer duty when flow fails.

## Simulation results

In the startup test, the lead pump delivered no water. The backup established flow 0.6 s after the transfer, or 2.6 s after the initial request. The single pump failed to establish flow during the six-second observation period.

![The backup pump restores flow after the lead pump fails](replay.gif)

The offline tests also covered alternating duty, loss of flow during operation and failure of both pumps. The model assumes an idealized pump response.

[View the dashboard](dashboard.png)

## Testing and limitations

The results come from an offline simulation. The SCL source is private. Compilation in STEP 7 V20 and tests in S7-PLCSIM V20 are pending.

## Use of AI

AI tools helped edit this README.
