# Supper Computers Overview

## IBM 7094

The IBM 7094 supercomputer initiated this memoir journey, which was soon replaced by the [Control Data Corporation 6600](CDC 6600.md) and [Control Data Corporation  7600](CDC 7600.md) supercomputers.

The website authority programmed and operated  these super computers

## Seymour Cray

Seymour Cray, renowned for his groundbreaking work at Control Data Corporation, revolutionized high-performance computing with his innovations in architecture. His pioneering concepts, including instruction pipelining, parallel execution, and the utilization of multiple peripheral processors, laid the foundation for the modern computing landscape. The CDC 6600, introduced in 1964, stands as a testament to Cray’s genius, widely regarded as the world’s first supercomputer. It boasted an astonishing speed, executing up to 3 million instructions per second, nearly ten times faster than any prior computer. Cray’s simplified and efficient designs not only pushed the boundaries of computing but also anticipated the concepts that would later become integral to today’s RISC processors.

## Early Super Computers

Operated and programming these early supercomputers from Control Data Corporation, specifically the
Control Data Corporation 6600 and 7600 super computers.

## Control Data Corporation 6600

[Control Data Corporation 6600](CDC 6600.md) 

Introduced in 1964, the [Control Data Corporation 6600](CDC 6600.md) is widely regarded as the first successful supercomputer, delivering up to about 3 megaFLOPS and outperforming the IBM Stretch by roughly a factor of three.​

It used a 60‑bit word, ones‑complement arithmetic, and an 18‑bit addressing scheme, with a central processor running at about 10 MHz and directly accessing up to roughly 960 KB of core memory.​

The [Control Data Corporation 6600](CDC 6600.md) organized memory as a single banked core store, while the 7600 introduced a two‑level core memory (small and large core) with pipelined transfers and higher bandwidth, effectively acting like an early main‑memory hierarchy.​

The machine’s architecture was “distributed”: one central scientific processor handled computation while ten 12‑bit peripheral processors performed operating system and I/O tasks in a barrel‑processor arrangement, allowing overlap of computation and I/O.​

The [Control Data Corporation 6600](CDC 6600.md) employed multiple functional units and a scoreboard mechanism to overlap instruction execution without out‑of‑order hardware, making it a precursor to later RISC and super scalar ideas.​

## Architectural Innovations

> Cray focused on minimizing component size and wiring length, reducing signal delays and allowing for faster clock speeds (the CPU operated at 10 MHz, far beyond most contemporaries).​
> 
> He devised a simplified central processor built for rapid logic and arithmetic, placing it at the heart of the machine's cross-shaped chassis, surrounded by circuit boards compactly arranged to maximize speed and minimize interference.​
> 
> The 6600 featured ten peripheral processors dedicated to I/O and housekeeping, letting the central processor focus exclusively on computations—a revolutionary design that foreshadowed modern multiprocessing and parallel architectures.​

## Component and Cooling Engineering

> Cray exploited the emerging technology of silicon transistors (much faster than previous germanium types), allowing the CPU to execute instructions in fewer cycles at higher speeds.​
> 
> He innovated assembly methods, using "cordwood" module construction to densely pack circuitry and keep wiring short, further boosting performance.​
> 
> Cray developed a robust cooling system using Freon (and in later designs, liquid nitrogen) for the modules, reducing thermal noise and ensuring reliability at high speeds.​
> 
## Design Philosophy and 

> Cray insisted on quiet, small teams, moving his lab to Chippewa Falls, Wisconsin for minimal management interference and maximal engineering focus.​
> 
> With a team of just 14 engineers and 4 programmers, Cray emphasized elegant simplicity, cutting instruction sets to essentials and maximizing throughput.​
> 
> The 6600's custom operator console replaced hundreds of switches and lights with screens and keyboards—an interface leap for the era.​
> 
## Legacy

> The CDC 6600’s architecture enabled major advances in scientific computing (simulating weather, nuclear reactions, and more) and sold over 100 units worldwide.​
> 
> Cray’s methods—parallel processing, simplified instruction sets, extreme physical and electrical efficiency—set foundations for future supercomputers and inspired industry rivals.​
> 
> Cray's meticulous focus on speed, simplicity, and parallelism—while leveraging groundbreaking transistor and cooling technology—made the CDC 6600 a quantum leap for computing performance.

## Cpu

>In the 6600 Computer, perhaps even more than in any previous computer, the control system is the difference. The essential premise of the Central Processor is "functional parallelism." Chapter V has dealt with the functional units. This chapter will show the methods employed to control these units in parallel.

>It is well to repeat the essentials of the "functional parallelism" of the
>6600 Computer. These are:
    >• Separate functional units,
    >• Registers for operands, indexes, and addresses,
    >• Instruction Stack,
    >• Reservation control, or Scoreboard.
>This last is the major part of the control system. There are, of course,other elements of the control system are also essential. For example, the operating system for the 6600 provides overall control of job scheduling,    allocation of CPU and storage, and the control of Input and Output.”

## Scoreboard

>A unique and essential part of the 6600 Central Processor control is the Unit and Register Reservation Control, or the Scoreboard. What is intended by this design is the simultaneous operation of functional units on a single instruction stream. Many operations in these units are quite independent of others, due to the relative simplicity of the instructions. It is often particularly apparent that a sequence of arithmetic or logical operations can be executed simultaneously with a sequence of control or house-keeping operations. Again, examples will be shown in which considerable overlap is possible even in the single sequence.

>One major premise of the Scoreboard design is that each new instruction be issued to its functional unit as early as possible to allow flowing instructions to be issued. In some cases, an issued instruction may be held up after issue awaiting input operands, while a following instruction may proceed without restraint.”

## Peripheral Processors

The processing requirements in an input-output section of any computer include the following:

>> - Transferring data between peripheral device and central storage.
>> - Controlling the initiation of peripheral device actions.
>> - Establishing priorities between devices.
>> - Buffering data between asynchronous devices.
>> - Interrupting the central processor for execution of priority tasks.

>This list is not exhaustive but illustrates the nature of the processing assigned to the ten small processors in the 6600 Computer. These Peripheral and Control Processors, or PPU’s, are constructed within the main frame cabinet of the 6600. This provides convenient use of identical logic and storage modules as in the central processor and central storage, plus the shared use of the power and cooling system. It also allows a unique form of design, called the “barrel.”

## Dead Start
A typical obstacle to the understanding of a complex instrument is the inability to discover the answer to the question, “How does it start?” This section is devoted to answering that question.
A first assumption is made that there are  peripheral devices capable of loading the computer’s operating system. These may be:
Magnetic tape
Punched cards
Magnetic disk.

A second assumption is made that a direct entry of “machine language” programs is possible from these devices. To activate the DEAD START sequence, the 6600 cabinet contains a panel containing several control switches and a 12 by 12 matrix of switches.

![](Dead%20Start.png)
Dead Start Panel


Reference: [DESIGN OF A COMPUTER. THE CONTROL DATA 6600 ](https://www.perplexity.ai/search/3995c0cc-d38b-49a6-bcf0-274350fefc97)


## [Control Data Corporation  7600](CDC 7600.md)


### [Summary]

[Comparison 6600 7600](https://ed-thelen.org/comp-hist/vs-cdc-6600.html)

## The Control Data 6600










[Table of Contents](#)
---- 

## The Control Data 7600

The CDC 7600, a landmark supercomputer designed by Seymour Cray for Control Data Corporation, was introduced in 1969. It held the title of the world’s fastest computer for most of the 1970s. The CDC 7600 succeeded the CDC 6600, maintaining code compatibility while significantly enhancing its performance. It is renowned for its groundbreaking hardware engineering and its profound influence on the design principles of subsequent CPUs.  
  
Key technical features include:
> 
> Performance: Achieved speeds exceeding 10 MIPS (millions of instructions per second), with floating-point throughput up to 40 megaflops. It typically ran five times faster than the CDC 6600.
> 
> Memory: Utilized a small-core memory of 65,536 60-bit words with a 27-nanosecond clock cycle.
> 
> Architecture: Streamlined instruction issue logic compared to the CDC 6600, enabling one instruction per cycle pipelined, in-order execution without the complex scoreboard out-of-order logic of its predecessor.
> 
> Hardware: Used high-speed discrete transistors in multi-board modules at a time when competitors were switching to integrated circuits.
> Design: Its large, U-shaped chassis provided efficient cooling and minimized wire lengths for reliability and speed.


The CDC 6600 and CDC 7600, early supercomputers designed by Seymour Cray, revolutionized high-performance computing in the 1960s and early 1970s. Notably, the CDC 7600, which was roughly quintuple the performance of the CDC 6600, held the title of the world’s fastest computer from 1964 to 1969. This machine catapulted Seymour Cray into the spotlight as a prominent supercomputer architect. The design of the CDC 7600 is well-documented in J. E. Thornton’s work titled “Design Of A Computer Control Data 6600,” available at [https://archive.computerhistory.org/resources/text/CDC/cdc.6600.thornton.design_of_a_computer_the_control_data_6600.1970.102630394.pdf](https://archive.computerhistory.org/resources/text/CDC/cdc.6600.thornton.design_of_a_computer_the_control_data_6600.1970.102630394.pdf). Among its architectural concepts, several later found application in the RISC (Reduced Instruction Set Computer) architecture.

Both Control Data Corporation computers employed 60-bit words and a central scientific processor complemented by multiple peripheral processors. However, the CDC 7600 distinguished itself by incorporating significantly higher clock speeds and enhanced pipelining capabilities.​

Both computers used 60‑bit words and a central scientific processor supported by multiple peripheral processors, but the [CDC 7600](CDC 7600.md) added much higher clock speed and deeper pipelining.​

The design of the machine is well documented in [Design Of A Computer Control Data 6600](https://archive.computerhistory.org/resources/text/CDC/cdc.6600.thornton.design_of_a_computer_the_control_data_6600.1970.102630394.pdf). The author was responsible for most of the detailed design.

Among several architectural concepts that later found use in [RISC - Reduced Instruction Set Computer](https://www.perplexity.ai/search/9e26c3ad-c6f6-416c-8e95-6a59683e730e).

The website author programmed and operated these super computers.

---
