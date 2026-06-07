# Jetson_Orin_Nano_Drone
This Repo describes and documents my journey making an autonomous drone running the Jetson Orin Nano. Follow me as I try and figure this out.

The biggest issue I have had making a drone coming from a mechatronics background is understanding all the jargon. ESC PDB bushless pixhawk oneshot Dshot etc. Hopefully I can break this and make it easier for future viewers and also leave this a reminder ot myself in case I forget.

## Useful Links
- [Flight Eval](https://flyeval.com/) provides an easy way to figure out what motor is required for the wheelbase, prop size, flight duration and weight.
- 

## Requirements
- Fly for 30 minutes (including travel time and mission)
- Be robust to most wind gusts
- 

## Bill of materials for different drone builds
I have been doing alot of reading and research, the biggest bottle neck I have come to realise is the 3115 900kv motors I have selected are very current demanding espeically with 3-blade propellors like the 10x5x3 with busts of 80A. I also noticed a reduced flight time as the thurst was higher but having a higher current drains the battery faster. I then discovered why 2-blade props where more popular on research drones since while they don't genrate as much thrust this lack fo thrust means they can fly longer but are less robust to wind and are unable to do dynamic movements.

Given my 10-inch drone uses 3115 900kv motors using 3-blade 10x4.5x3 props my max current burst is 60A which means I need a power distirbution board and power module that can handle 320A; this puts me in the categorey of Industrial grade drones, the original power distirubtion boards that came with my Drone frames cannot handle such current loads.

| Component | S500 Long-Endurance | F450 Option A (Matek) | F450 Option B (Mauch) | 7" Drone |
|------------|---------------------|------------------------|------------------------|----------|
| Frame | Holybro S500 | DJI F450 | DJI F450 | 7" Carbon Frame |
| Propellers | 11" 2-Blade | 10x4.5x2 | 10x4.5x2 | 7x5x3 Tri-Blade |
| Battery | 6S 10000mAh Li-Ion/LiPo | 6S 5200mAh LiPo | 6S 5200mAh LiPo | 6S 1500-2200mAh LiPo |
| Motors | Readytosky 3115 900KV | Readytosky 3115 900KV | Readytosky 3115 900KV | Holybro 2216 920KV |
| ESC | Hobbywing 80A | SEQURE Blueson A2 70A | Hobbywing 80A | 4-in-1 45A-60A |
| Power Distribution Board | Holybro 300A PDB | Matek PDB-HEX 2-12S | Holybro 300A PDB | Holybro PDB |
| Power Monitor | Matek or PM08-CAN | Matek Power Module | Mauch PL-200 | Built into FC/PDB |
| BEC | Matek BEC | Matek BEC | Mauch 017 BEC | 5V BEC |
| Flight Controller | Cube Orange | Pixhawk 2.4.8 | Cube Orange | Pixhawk / SpeedyBee |
| Connector | XT90 | XT90 | XT90 | XT60 |
| Main Battery Wire | 10 AWG | 10 AWG | 10 AWG | 12-14 AWG |
| Expected Use | Long endurance mapping | General-purpose UAV | Premium power system UAV | FPV / Fast autonomous drone |
