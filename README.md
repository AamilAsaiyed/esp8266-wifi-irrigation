# Wi-Fi-Controlled Time-Based Irrigation

Schedules solenoid-valve actuation over Wi-Fi without claiming closed-loop watering.

**Technical study** · ESP8266, actuators, IoT

## Scope and contribution

Time-based irrigation automation prototype.

## System architecture

```text
Wi-Fi configuration → programmed schedule → ESP8266 timer logic → valve driver → solenoid valve
```

## How it was built and checked

1. Capture a configuration from the local interface and translate it into timing decisions.
2. Use a separate switching stage for the valve load instead of driving it directly from the controller.
3. Test manual control and scheduled transitions separately.

## Results and limitations

Open-loop scheduled watering; the project did not measure water savings or crop yield and does not sense soil-moisture feedback.

## Contents

| Path | Purpose |
| --- | --- |
| [`docs/architecture.md`](docs/architecture.md) | Engineering details and validation boundary |
| [`media/README.md`](media/README.md) | Project-specific evidence index |

**Source status:** This is a project write-up. The original implementation has not been verified for public release, so this repository does not provide flashable firmware or runnable source.
