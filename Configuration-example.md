As said before, configuration part is managed by the [Typesafe Config](https://github.com/typesafehub/config "Typesafe Config"). Thus, be aware to properly configure PowerAPI from a `.conf` file(s).

Let us take an example for the `org.powerapi.module.cpu.dvfs` module, which implements the PowerAPI CPU power model using the [CMOS CPU power formula](http://en.wikipedia.org/wiki/CMOS "CPU power formula"), `P = c * f * V * V`, where `c` constant, `f` a frequency and `V` its associated voltage.

To compute this formula, `org.powerapi.module.cpu.dvfs` module has to know:
* the CPU [Thermal Design Power](http://en.wikipedia.org/wiki/Thermal_design_power "Thermal Design Power") value;
* the array of frequency/voltage used by the CPU.

This information can be written in a configuration file as the following:

```
powerapi {
	cpu {
		tdp = 105
		frequencies = [
			{ value = 1800002, voltage = 1.31 }
			{ value = 2100002, voltage = 1.41 }
			{ value = 2400003, voltage = 1.5 }
		]
	}
}
```
