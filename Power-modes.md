The spacelinux distribution supports multiple power modes to allow power tweaking in space. The power modes below were made and calculated with the [NVIDIA Power Estimator](https://jetson-tools.nvidia.com/powerestimator/).

The displayed **power budgets are max values** calculated with high CPU and memory load, resulting in a (much) lower power consumption most of the time. In addition, the power budgets **don't include any extra functions** like Ethernet, USB, PCI-E or Video Decoding because this is considered non-standard in space applications.

The GPU TPC (essentially the amount of clusters) is fixed at 2 in every mode. Changing the GPU TPC will require a reboot, which is not desired in space where uptime is a common concern. In addition, the max GPU frequency is kept low on purpose because the GPU is not considered a (crucial) component used in space missions. This can be tweaked to specific mission purposes if needed. 

All 6 CPUs are online in all power modes because the cluster with realtime-optimized cores (nr. 4 and 5) needs to stay active to perform realtime-tasks and to keep the max latency low. However, there are several CPU Idle-states supported by the Jetson Orin SoC wich will lower the energy consumption per core when needed.

The difference between power modes is rather small to allow the system to tweak the current power setting according to the current needs. A max mode is provided when ultra performance is needed from the system.

The following tables show the properties of the different power modes for each currently supported board.

## NVIDIA Jetson Orin Nano Super 8GB

| Property                    | Mode 0 | Mode 1 | Mode 2   | Mode 3 |
|-----------------------------|-------|-------|-------|-------|
| Max. Power Consumption                | 9W   | 11W    | 14W   | 17W   |
| Mode ID                     | 0     | 1     | 2     | 3     |
| Online CPU                  | 6     | 6     | 6     | 6     |
| Max. CPU maximal frequency (MHz) | 806.4 | 1190.4   | 1190.4| 1728  |
| GPU TPC                     | 2     | 2     | 2     | 2     |
| Max. GPU maximal frequency (MHz) | 306| 510   | 510   | 510   |
| Memory maximal frequency (MHz) | 2133  | 2133  | 3199  | 3199  |

**Important:** in order to use the power modes defined in the table above, the Jetson Orin Nano (8GB) needs to be flashed with the `jetson-orin-nano-devkit-super` config. For this, L4T R36.4.3 and Jetpack 6.2 are needed.
