# Automatic Chiller Sequencing System

**Author:** Nikul Prajapati , M.Sc. Electrical Engineering and Information Technology (Automation), TH Deggendorf.

This case study models three virtual 40 kW chillers serving a changing synthetic load. A one-second sequencer stages one unit per scan, enforces a 15 s minimum run time and a 20 s minimum off time, and reports unmet load during rapid changes.

## Measured offline result

The 180 s stress replay produced 7 starts, 4 stops, a 65 kW peak unmet load, and 985 kW·s cumulative unmet load. An immediate-staging comparison produced 10 starts and 7 stops with no unmet load. The result shows the cycling-versus-response trade-off caused by the timer constraints.

The data and renders are synthetic, deterministic, and generated offline. Native TIA Portal V20 compilation and S7-PLCSIM execution were not observed for this run. The public view intentionally contains no source code, raw traces, tests, configuration, archives, or private links.

## Preview

- [Dashboard](dashboard.png)
- [Animated replay](replay.gif)

Nikul Prajapati , M.Sc. Electrical Engineering and Information Technology (Automation), TH Deggendorf.
