Epidemic Simulator is a tool to simulate the SIR epidemic model described as follows:

```
S' = θR - βSI
I' = βSI - γI
R' = γI - θR
```

where

```
S(t): Susceptible people
I(t): Infectious people
R(t): Recovered people
```

The simulation by this tool is a kind of cellular automaton.  

### Setup
[Download the app](https://github.com/sakapon/Tools-2017/raw/master/Downloads/EpidemicSimulator-1.0.2.zip).

### Usage
Execute `EpidemicSimulator.exe`.  
Set parameters on the right side, and click the ON/OFF toggle switch.  
You can vary some parameters in real time.

![EventLogPicker-CSV](https://github.com/sakapon/Tools-2017/blob/master/Images/EventLogPicker/EventLogPicker-CSV.png)

### System Requirements
- .NET Framework 4.5

### Release Notes
- **v1.0.2** The first release.
