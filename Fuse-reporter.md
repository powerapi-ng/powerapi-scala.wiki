## Details

You can use this reporter by using the given actor:  ```FuseReporter ```.

For using this reporter with the API:

```scala
val cpu_simple = new PowerMeter(actorRefFactory, Seq(ProcFSCpuSimpleModule())) // module creation
val fuse = actorRefFactory.actorOf(Props(classOf[FuseReporter], cpu_simple)) // actor creation
```