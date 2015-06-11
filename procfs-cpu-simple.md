## Details

You can use this module by using the given companion object:  ```ProcFSCpuSimpleModule ```.

## Configuration

### TDP

- CPU Thermal Design Power ([TDP](http://en.wikipedia.org/wiki/Thermal_design_power)) value.
- Default value : `0`

#### Example
```
powerapi.cpu.tdp = 35
```

### TDP factor (optional)

- CPU Thermal Design Power (TDP) factor. (see JouleSort: A Balanced Energy-Efﬁciency Benchmark, by Rivoire et al.)
- Default value : `0.7`

#### Example
```
powerapi.cpu.tdp-factor = 0.7
```