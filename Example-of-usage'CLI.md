## What is the CPU energy spent by the 123 process? Please give me fresh results every 500 milliseconds

To do this with CLI, you have to type this following command at the root folder of the PowerAPI archive:

```bash
./bin/powerapi \
    modules proc-cpu-simple \
    monitor \
      --frequency 500 \
      --targets 123 \
      --console
```