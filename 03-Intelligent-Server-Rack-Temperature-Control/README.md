# 03 · Intelligent Server Rack Temperature Control

Can a rack average conceal a hot spot? During a two-minute synthetic load test, the upper temperature sensor went offline for 20 seconds. The chart follows the simulated rack itself, so the hottest zone stays visible during the outage.

**Peak temperature fell by 5.16 °C** in this comparison. Staged cooling reached 33.01 °C versus 38.17 °C with average-based control. The cooler run required 61 additional seconds of combined fan activity. Electrical energy was not measured.

![Offline comparison of modeled rack temperatures](dashboard.png)

## Synthetic replay

![Offline replay showing fan activity and the upper sensor outage](replay.gif)

These offline results depend on a simplified thermal model. STEP 7 V20 compilation and S7-PLCSIM V20 execution remain pending.

Nikul Prajapati , M.Sc. Electrical Engineering and Information Technology (Automation), TH Deggendorf.
