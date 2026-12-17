# Architecture and validation

## Signal flow

```text
Wi-Fi configuration → programmed schedule → ESP8266 timer logic → valve driver → solenoid valve
```

## Implementation notes

- Capture a configuration from the local interface and translate it into timing decisions.
- Use a separate switching stage for the valve load instead of driving it directly from the controller.
- Test manual control and scheduled transitions separately.

## Evidence and constraints

Open-loop scheduled watering; the project did not measure water savings or crop yield and does not sense soil-moisture feedback.

Exact wiring, firmware revisions and run commands should be documented against the original implementation before labeling the project reproducible. Do not assume values from similar builds.