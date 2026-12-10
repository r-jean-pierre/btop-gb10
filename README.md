# btop-gb10

Enhanced btop v1.4.8 for NVIDIA GB10 / DGX Spark
with native ACPI fan monitoring.

![Platform](https://img.shields.io/badge/Platform-NVIDIA_GB10-green)
![Architecture](https://img.shields.io/badge/Architecture-ARM64-blue)
![Version](https://img.shields.io/badge/btop-1.4.8-orange)
![License](https://img.shields.io/badge/License-Apache_2.0-blue)

## Screenshot

![GB10 Fan Monitoring](Img/btop-gb10-screenshot.png)

## Features

- Native FAN0 and FAN1 RPM monitoring.
- Real-time fan speed percentages and graphical meters.
- Fan indicators integrated into the CPU/GPU statistics panel.
- NVIDIA GPU monitoring preserved.
- Stable ACPI device identification.
- No firmware downgrade required.
- No kernel modifications.
- No root privileges required for monitoring.

## Tested platform

- NVIDIA GB10 / DGX Spark
- Gigabyte GB10 hardware
- Ubuntu 24.04 ARM64
- GCC 14.2
- btop 1.4.8

## Build and installation

Install the upstream build dependencies and GCC 14.

```bash
git clone https://github.com/r-jean-pierre/btop-gb10.git
cd btop-gb10

make -j4 CXX=g++-14 GPU_SUPPORT=true INTEL_GPU_SUPPORT=true

sudo install -m 755 bin/btop /usr/local/bin/btop-gb10
```

## Usage

```bash
btop-gb10
```

## Fan monitoring

Fan speeds are collected through Linux hwmon
using the ACPI device identifiers:

- FAN0: PNP0C0B:00
- FAN1: PNP0C0B:01

Percentages are calculated relative to a reference
maximum speed of 4350 RPM.

## Known limitations

- Fan monitoring only, no fan speed control.
- Percentages do not represent PWM duty cycle.
- Other hardware platforms have not been validated.
- Fan indicators may display N/A on unsupported hardware.

## Credits

Based on the original btop project by Aristocratos
and its contributors.

https://github.com/aristocratos/btop

See [original documentation](README.upstream.md).

## License

Apache License 2.0.
See [LICENSE](LICENSE).
