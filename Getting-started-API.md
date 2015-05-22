## How to acquire it

There are two ways to acquire PowerAPI: With or without Maven repositories. In other words, directly from Maven repositories (to get stable or snapshot versions), or from our Git repository (to get the source code).

### With Maven repositories

**Stable versions** are available from the [Maven central repository](http://search.maven.org "Maven central repository").

**Snapshot versions** are available from the [OSS Sonatype repository](https://oss.sonatype.org "OSS Sonatype repository"). Thus, you have to add this following repository location:

- pom.xml
```xml
<repository>
  <id>OSS Sonatype snapshot repository</id>
	<url>https://oss.sonatype.org/content/repositories/snapshots</url>
	<snapshots>
		<enabled>true</enabled>
	</snapshots>
</repository>
```
- build.sbt
```
resolvers ++= Seq(
  "OSS Sonatype snapshot repository" at "https://oss.sonatype.org/content/repositories/snapshots"
)
```

### Without Maven repositories

Without Maven repositories, you have to deal with our Git repository as explain below:

To acquire PowerAPI, simply clone it via your Git client:

```bash
git clone git://github.com/Spirals-Team/powerapi
```

As PowerAPI is a [sbt](http://www.scala-sbt.org/) managed project, you have to launch the `publishLocal` command at the root directory (here, `POWERAPI_DIR`) in order to compile and install it to your local machine.
To be able to use the metrics from the hardware counters, PowerAPI has to be installed and used as a root user.

```bash
cd $POWERAPI_DIR
sudo sbt publishLocal
```

## How to use it

You can use PowerAPI as a _Jar project_ in your `pom.xml` or `build.sbt` file by adding these following lines:
- pom.xml
```xml
<dependency>
	<groupId>org.powerapi</groupId>
	<artifactId>powerapi-core_2.11</artifactId>
	<version>3.1</version>
</dependency>
```
- build.sbt
```
libraryDependencies += "org.powerapi" % "powerapi-core_2.11" % "3.1"
```

<span id="configuration">## How to configure it</span>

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
