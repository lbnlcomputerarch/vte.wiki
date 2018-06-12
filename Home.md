# Verilator Testbench Environment (VTE)
### Abstract
VTE is a library that allows fast and simple generation of C++ testers for modules written in [Chisel](https://chisel.eecs.berkeley.edu) and build an efficient interface to existing C++ based simulators. It contains Scala-based interface and C++ testbench class. Scala interface interacts with Firtl Interpreter and generates a basic set of C++ testbench files. These files contain the list of the Device Under Test (DUT) input-output ports as well as their parameters. C++ testbench provides functionalities similar to the Chisel PeekPokeTester, such [PeekPokeTester](https://github.com/freechipsproject/chisel-testers) as poke, expect, step functions. As a backend it uses Verilator.

### Authors
Albert Chen (University of Berkeley, CA), Anastasiia Butko, Farzad Fatollahi-Fard, David Donofrio, George Michelogiannakis, John Shalf (Lawrence Berkeley National Laboratory, 1 Cyclotron Road, Berkeley, California 94720)

## Getting Started
### Dependencies
* sbt
* chisel3 (uploaded by sbt automatically)
* lang++ or g++
* verilator (v.3.904 or earlier)

### How to include VTE to your chisel project?
Get a chisel3 template project from [chisel-template](https://github.com/ucb-bar/chisel-template) and enter the directory:

`cd MyChiselProject/`

Adding the VTE submodule. Add a following line to the build.sbt:

`unmanagedSourceDirectories in Compile += baseDirectory.value / "/vte"`

Create the .gitmodule file:

`touch .gitmodules`

Add the following lines to the .gitmodule file:

```scala
[submodule "vte"]
         path = vte
         url = https://github.com/lbnlcomputerarch/vte.git
```

Run the following command to add the VTE submodule:

`git submodule update --init`

or 

`git submodule add https://github.com/lbnlcomputerarch/vte.git vte`

### Generate C++ testbench files using VTE Driver in Main.scala

Create a Main.scala file in `src/main/scala/` that contains the following code:

```scala
package gcd
 
import chisel3._
import vte._
 
object Main {
  def main(args: Array[String]) {
    var moduleName: String = "gcd"
    val moduleToTest = () => new GCD
    VDriver(moduleToTest)	
  }
}
```

Run the sbt command:

`sbt run`

You will see the following output:

```
...
[info] Running gcd.Main 
[info] [0.003] Elaborating design...
[info] [0.100] Done elaborating.
Total FIRRTL Compile Time: 855.4 ms
verilator 
./MyChiselProject/src/test/cpp/gcd/testbench.cpp ./MyChiselProject/test_run_dir/gcd.GCD148322558/bits.cpp --cc ./MyChiselProject/test_run_dir/gcd.GCD148322558/GCD.v --assert -Wno-fatal -Wno-WIDTH -Wno-STMTDLY --trace -O1 --top-module GCD +define+TOP_TYPE=VGCD +define+PRINTF_COND=!GCD.reset +define+STOP_COND=!GCD.reset -CFLAGS -std=c++11 -Wno-undefined-bool-conversion -pedantic -O1 -DTOP_TYPE=VGCD -DVL_USER_FINISH -include VGCD.h --compiler clang -Mdir ./MyChiselProject/test_run_dir/gcd.GCD148322558 --exe ./MyChiselProject/test_run_dir/gcd.GCD148322558/GCD_main.cpp
[success] Total time: 13 s, completed Feb 12, 2018 2:33:27 PM
```