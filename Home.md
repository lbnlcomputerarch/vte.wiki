# Verilator Testbench Environment (VTE)
### Abstract
VTE is a library that allows fast and simple generation of C++ testers for modules written in [Chisel](https://chisel.eecs.berkeley.edu) and build an efficient interface to existing C++ based simulators. It contains Scala-based interface and C++ testbench class. Scala interface interacts with Firtl Interpreter and generates a basic set of C++ testbench files. These files contain the list of the Device Under Test (DUT) input-output ports as well as their parameters. C++ testbench provides functionalities similar to the Chisel PeekPokeTester, such [PeekPokeTester](https://github.com/freechipsproject/chisel-testers) as poke, expect, step functions. As a backend it uses [Verilator](https://www.veripool.org/projects/verilator/wiki/Intro).

### Motivation

Integration with existing system simulators written in C++, e.g. SST, gem5, BookSim, etc.

![Improving testing environment](https://github.com/lbnlcomputerarch/vte/blob/master/images/vte_idea.png)

VTE is a library that allows fast and simple generation of C++ testers for modules written in Chisel and builds an efficient interface to existing C++ based simulators:

A. Scala-based Driver generates C++ Library (verilator APIs, DUT input/output bundles, testbench etc.)

B. Test file contains similar to chisel PeekPoke Test instructions

C. VTE generates the Makefile that automatically combines all generated files to create the executable

![VTE overview](https://github.com/lbnlcomputerarch/vte/blob/master/images/overview.png)

### Authors
[Anastasiia Butko](https://crd.lbl.gov/departments/computer-science/computer-architecture-group/staff/anastasiia-butko/) (Lawrence Berkeley National Laboratory), Albert Chen (University of Berkeley, CA), Farzad Fatollahi-Fard, David Donofrio, John Shalf (Lawrence Berkeley National Laboratory)

### License
Verilator Testbench Environment (VTE)  Copyright (c) 2018, The Regents of the University of California, through Lawrence Berkeley National Laboratory (subject to receipt of any required approvals from the U.S. Dept. of Energy).  All rights reserved.
Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:

(1) Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.

(2) Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.

(3) Neither the name of the University of California, Lawrence Berkeley National Laboratory, U.S. Dept. of Energy, nor the names of its contributors may be used to endorse or promote products derived from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

You are under no obligation whatsoever to provide any bug fixes, patches, or upgrades to the features, functionality or performance of the source code ("Enhancements") to anyone; however, if you choose to make your Enhancements available either publicly, or directly to Lawrence Berkeley National Laboratory, without imposing a separate written license agreement for such Enhancements, then you hereby grant the following license: a  non-exclusive, royalty-free perpetual license to install, use, modify, prepare derivative works, incorporate into other computer software, distribute, and sublicense such enhancements or derivative works thereof, in binary and source code form.