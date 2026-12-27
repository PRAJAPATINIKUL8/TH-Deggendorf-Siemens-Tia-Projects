# 02 · Dual Pump Automatic Failover System

A cooling pump received a start command but delivered no water. How long did the loop wait for confirmed flow?

In the synthetic startup-failure test, the backup proved flow **0.6 seconds after transfer** and **2.6 seconds after the initial request**. The lead-only comparison had no proven flow during the full six-second observation window.

The offline tests also covered alternating duty, loss of flow during service and failure of both pumps. These results depend on an idealized pump response. STEP 7 V20 compilation and S7-PLCSIM V20 execution are pending.

![Offline dashboard comparing time to confirmed flow](dashboard.png)

## Offline replay · synthetic data

![The lead pump fails to start and the backup restores flow](replay.gif)

Nikul Prajapati , M.Sc. Electrical Engineering and Information Technology (Automation), TH Deggendorf.
