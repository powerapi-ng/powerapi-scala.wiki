## What is the CPU energy spent by the 123 process? Please give me fresh results every 500 milliseconds

To do this (under Linux systems) with CLI, you have to type this following command at the root folder of the PowerAPI archive:

```bash
./bin/powerapi \
    modules procfs-cpu-simple \
    monitor \
      --frequency 500 \
      --targets 123 \
      --console
```

And this command for Windows and Mac OS X:

```bash
./bin/powerapi \
    modules sigar-cpu-simple \
    monitor \
      --frequency 500 \
      --targets 123 \
      --console
```