Epidemic Simulator is a tool to simulate the SIR epidemic model described as follows:

```
S' = θR - βSI
I' = βSI - γI
R' = γI - θR
```

where

```
S(t): susceptible people
I(t): infected people
R(t): recovered people
β: infection rate
γ: recovery rate
θ: deimmunization rate
```

The simulation by this tool is a kind of cellular automaton.  

### Setup
[Download the app](https://github.com/sakapon/Tools-2017/raw/master/Downloads/EpidemicSimulator-1.0.2.zip).

### Usage
Execute `EpidemicSimulator.exe`.  
Set parameters on the right side, and click the ON/OFF toggle switch.  
You can vary some parameters in real time.

![Epidemic-Parameters](https://github.com/sakapon/Tools-2017/blob/master/Images/EpidemicSimulator/Epidemic-Parameters.gif)  
![Epidemic-Wave](https://github.com/sakapon/Tools-2017/blob/master/Images/EpidemicSimulator/Epidemic-Wave.gif)

Parameters:
- Initial Settings
  - Width
  - Height
  - SIR Ratio of Population
- Real-time Settings
  - Infection Rate
  - Recovery Rate
  - Deimmunization Rate
  - Looping Map: whether the disease propagate to the other side on the edge of the map
  - Interval (second): time interval between turns

![Epidemic-Wave](https://github.com/sakapon/Tools-2017/blob/master/Images/EpidemicSimulator/Epidemic-Wave.gif)

### System Requirements
- .NET Framework 4.5

### Release Notes
- **v1.0.2** The first release.
