# DIO SMA

DIO_SMA 8 channel isolated digital input/output EEM 

Design files (schematics, PCB layouts, BOMs) can be found at [DIO_SMA/releases](https://github.com/sinara-hw/DIO_SMA/releases).

## Overview

DIO_SMA is an extension module supplying 8 digital IOs via front-panel SMAs. The IOs are divided into two banks of 4, with per-bank ground isolation. The direction (input/output) and termination (high-Z/50R) is selectable on a per-channel basis via I2C or on-board switches. Outputs can supply valid TTL level into 50Ohm, and can tolerate an indefinite short-circuit to ground.
Features:
- selectable 50Ohm termination with LED indicators
- min pulse width 5ns, 
- max 150MHz toggle rate with 50% duty cycle
- IO direction switched in groups of 4 channels
- panel width: 4HP

[![DIO SMA v1.1 top](https://raw.githubusercontent.com/wiki/sinara-hw/sinara/images/DIO_SMA_v1.1_top_small.jpg)](https://raw.githubusercontent.com/wiki/sinara-hw/sinara/images/DIO_SMA_v1.1_top_small.jpg)


