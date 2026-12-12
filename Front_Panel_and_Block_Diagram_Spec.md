# Front Panel and Block Diagram specification

## Panel groups

### Header and mode
- Title: Digital Distance Measurement & Error Analysis
- Mode selector: Simulation / Hardware
- Status: SIMULATION, DAQ READY, MEASURING, NO ECHO / TIMEOUT, or DAQ ERROR
- Device indicator: actual NI MAX alias, such as Dev1

### Inputs
- Reference Distance (cm), default 20.000
- Ambient Temperature (°C), default 20.0
- Manual Echo Time (µs), enabled only in Simulation mode
- CSV File Path
- Log Samples to CSV toggle

### Results
- Echo Pulse Width (µs)
- Measured Distance (cm)
- Signed Error (cm)
- Absolute Error (cm)
- Percentage Error (%)
- Optional multi-sample summaries: Mean Signed Error, MAE, RMSE

Use fixed precision and label every unit. Suggested display precision: 3 decimals for distance/error and 1 decimal for percentage.

### Actions and chart
- Calculate / Log Sample — one calculation and one optional CSV row per press in Simulation mode.
- Run / Stop Acquisition — Hardware mode; valid samples are logged when Log Samples to CSV is on.
- Export CSV
- Clear Chart
- Distance vs. Sample waveform chart, with reference distance as a second plot or clearly labeled reference line.

Show only valid measurements as distance chart points. Never chart a timeout or invalid value as zero. A Simulation click adds one point.

## Block Diagram flow

The mode selector feeds a Case Structure. The Simulation case takes manual echo µs. The Hardware case generates a trigger, reads the CI pulse width, and converts seconds to µs. Both cases feed the same validation, calculation, display, chart, and logging path.

Keep all DAQmx VIs in the Hardware case. Simulation must contain no DAQmx calls. Suggested sections:
1. Input selection
2. Validation and status classification
3. Distance and error calculation
4. Indicator/chart update
5. Optional CSV row creation
6. Hardware task cleanup on Stop/error/mode change

## CSV schema

Timestamp_Local,Mode,Sample_Number,Temperature_C,Echo_Time_us,Reference_Distance_cm,Measured_Distance_cm,Signed_Error_cm,Absolute_Error_cm,Percentage_Error_pct,Status

Use SIMULATION or HARDWARE in Mode and a consistent timestamp such as yyyy-MM-dd HH:mm:ss.fff. Leave calculated fields blank for invalid/no-echo rows and put the reason in Status.

