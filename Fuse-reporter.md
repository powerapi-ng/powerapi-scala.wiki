## Details

You can use this reporter by using the given actor:  ```FuseReporter ```.
For more information about Fuse, see this [page] (http://fuse.sourceforge.net/).

For using this reporter with the API:

```scala
val cpu_simple = new PowerMeter(actorRefFactory, Seq(ProcFSCpuSimpleModule())) // module creation
val fuse = actorRefFactory.actorOf(Props(classOf[FuseReporter], cpu_simple)) // actor creation
```

## Configuration

### fuseFileName

- The mounting path of the virtual file system
- Default value : `./test`

#### Example
```
powerapi.fuse.filename = "/PowerAPI/fuse"
```

## Execution

In these exemples, the current directory is the mounting path of the virtual file system.

To see all monitored processes :

```bash
ls -al ./energy/
```

To start monitoring of the 123 process:

```bash
mkdir ./energy/123
```

To see the power consumption of the 123 process


```bash
cat ./energy/123/power
```


To see the energy consumption of the 123 process


```bash
cat ./energy/123/energy
```


To stop monitoring of the 123 process:

```bash
rmdir ./energy/123
```