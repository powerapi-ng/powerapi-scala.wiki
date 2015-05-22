Process-level energy monitoring is based on a periodically computation that can be expressed via the API. Here there are several examples to describe PowerAPI's API:

## What is the CPU energy spent by the 123 process? Please give me fresh results every 500 milliseconds

Assume that process run under Linux, using a [procfs](http://en.wikipedia.org/wiki/Procfs "Procfs") file system on a _standard_ CPU architecture.
Thus, we need to use the _dvfs_ CPU `Module` implementation [DVFS](http://en.wikipedia.org/wiki/Voltage_and_frequency_scaling "DVFS") version. Add to this the desire to display CPU energy spent by process into a console. So we need to:

- Choose the required module(s):

```scala
val dvfs = PowerMeter.loadModule(CpuDvfsModule())
```

- Create the output object:

```scala
val console = new ConsoleDisplay
```
- Ask to PowerAPI to provide the CPU energy spent by the 123 process during 5 minutes, every 500 milliseconds, using a _console Reporter_ and aggregating results produced every 500 milliseconds:

```scala
val monitoring = dvfs.monitor(500.milliseconds)(123) to console
dvfs.waitFor(5.minutes)
monitoring.cancel
dvfs.shutdown
```

## Based on the first request, how can I display CPU energy information into a chart too?

Based on the previous code, we simply have to add a new `Reporter` which will be able to display CPU energy information into a chart.
PowerAPI integrates a `Reporter` using the [JFreeChart](http://www.jfree.org/jfreechart "JFreeChart") Java graph library. So let's add it to the PowerAPI system:

```scala
val chart = new JFreeChartDisplay
monitoring to chart
```

Do not forget to configure correctly the modules (see an [example](https://github.com/Spirals-Team/powerapi/wiki/Configuration-example) on how to configure a module)