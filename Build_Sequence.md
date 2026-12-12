# Build sequence — LabVIEW 2019 or 2020

This is a construction guide for the native project. The Front Panel specification lists every control and indicator.

## 1. Create the project and VI

1. In LabVIEW 2019 or 2020, choose Create Project → Empty Project.
2. Save as Digital_Distance_Error_Analysis.lvproj at the starter root.
3. Create a blank VI and save it as LabVIEW/Digital_Distance_Analysis.vi.
4. Add the VI to the project and save a backup copy.

## 2. Build the Front Panel

Use numeric controls for reference distance, room temperature, and simulation echo time. Create an enum or ring control with Simulation and Hardware modes. Follow the Front Panel specification.

Recommended defaults:
- Mode: Simulation
- Reference distance: 20.000 cm
- Ambient temperature: 20.0 °C
- Manual echo time: 1000 µs
- Status: SIMULATION — no DAQ calls made

## 3. Build the shared calculation path

Inputs: echo pulse width in microseconds, ambient temperature in °C, reference distance in cm. Use Documentation/Formulas_and_Simulation.md. Convert hardware DAQmx seconds to microseconds once; simulation input is already microseconds.

Validate before calculating:
- Echo time must be greater than zero.
- Reference distance must be greater than zero before percentage error is calculated.
- A timeout/no-echo result is a status, not a zero-distance measurement.

Show signed, absolute, and percentage error. Display N/A for percentage error when reference distance is zero.

## 4. Implement Simulation first

Simulation must not start, reserve, or call any DAQmx task. The user enters a manual echo time and presses Calculate / Log Sample. One press produces exactly one result, at most one chart point, and at most one CSV row. This avoids repeatedly recording an unchanged manual input.

Compare the result indicators with Data/Simulation_Test_Cases.csv. Include the zero-echo and zero-reference cases.

## 5. Add Hardware mode

Keep DAQmx task creation and I/O inside the Hardware case. Follow Hardware/USB6211_Hardware_and_DAQmx.md.

Single measurement order:
1. Start the CI Pulse Width task so it is armed.
2. Generate one 10 µs trigger pulse using the single-pulse CO task.
3. Read one CI pulse-width sample in seconds with a finite timeout.
4. Convert to microseconds and pass to the shared calculation path.
5. Wait at least 60 ms before the next trigger.
6. On Stop or error, stop and clear tasks and leave the trigger output idle-low.

If no pulse arrives before timeout, show NO ECHO / TIMEOUT. Do not reuse the previous reading as a new sample.

## 6. CSV export

Use the column order in Data/Experiment_Results_Template.csv. Include mode and status so simulated and hardware data can be separated.

For the first version, accumulate rows in memory and export the complete 2D table with Write Delimited Spreadsheet.vi. If adding per-sample append logging, write the header only once and wire file-operation errors.

## 7. Finish

Add chart points only for valid measurements. Keep Simulation as the startup mode. Show the actual device alias in Hardware mode. Save the VI and project. Record LabVIEW/DAQmx versions, device alias, wiring, and any measured calibration offset in the project notes.

This package is a specification. The VI is runnable only after it is created and checked in LabVIEW 2019 or 2020 with the required DAQmx software and hardware.

