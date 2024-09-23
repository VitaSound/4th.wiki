# MC14500 - Motorola

The MC14500 was a [family](https://en.wikichip.org/wiki/microprocessor_family) of [1-bit](https://en.wikichip.org/wiki/1-bit_architecture) task-oriented [microprocessor](https://en.wikichip.org/wiki/microprocessor) chipsets designed by [Motorola](https://en.wikichip.org/wiki/Motorola) in the late 1970s intended to replace older relay-based [ladder logic](https://en.wikichip.org/w/index.php?title=ladder_logic&action=edit&redlink=1) as a cheap [programmable logic controller](https://en.wikichip.org/w/index.php?title=programmable_logic_controller&action=edit&redlink=1). Production continued well into the 1990s.

# Overview

MC14500, Industrial Control Unit (ICU), was a very simple, small-scale integration (SSI), 1-bit microprocessor designed by Motorola. Intended to serve as a very simple programmable logic controller and replace and simplify older machinery, the MC14500 cheap price and ease of many uses allowed it to be sold and used in many additional areas. Maximum flexibility was offered by the chip as a result of having no provisions for instruction or data addressing, leaving it to the system designers.

The MC14500 was also very easy to manufacture. During the early 1980s the chip ease of manufacturability was the reason it entered mass production in a number of large facilities in China (e.g., [Shanghai Radio Factory 14](https://en.wikichip.org/w/index.php?title=Shanghai_Radio_Factory_14&action=edit&redlink=1))

# Members

| Part  | Description |
| ------------- | ------------- |
| [MC14500B](https://en.wikichip.org/wiki/motorola/mc14500/mc14500b)  | Microprocessor  |
| MCM7641  | Program Counter  |
| MC14099  |   |
| MC14512  |   |
| MC14599  |   |
| MC14168  | EPROM  |

# Architecture

The MC14500B is a true [1-bit](https://en.wikichip.org/wiki/1-bit_architecture) microprocessor - all operations are done on single-bit operands. The MC14500B comes with an internal clock that may be controlled via an external resistor. While designed to run at 1 MHz, it may be tuned down to 10 KHz or hooked up to an external clock altogether.

The MC14500B does not include any on-chip memory nor a [program counter](https://en.wikichip.org/wiki/program_counter). A program counter is not provided because this MPU has no notion of memory at all, and by extension no notion of addresses. It implements an early [Harvard architecture](https://en.wikichip.org/w/index.php?title=Harvard_architecture&action=edit&redlink=1) type of flow where separate instruction lines and data lines are fed to it. Individual instructions and values are fed in each clock cycle and the result can be read via a number of output lines. Typically a [PROM](https://en.wikichip.org/w/index.php?title=PROM&action=edit&redlink=1) chip such as the [MCM7641](https://en.wikichip.org/w/index.php?title=motorola/mcm7641&action=edit&redlink=1) and PC such as the [MC145168](https://en.wikichip.org/w/index.php?title=motorola/mc145168&action=edit&redlink=1) were used to form a complete system. Because this was done externally, in theory at least, this MPU can support any amount of memory needed.

The MC14500B has a number of output lines to help facilitate [subroutine](https://en.wikichip.org/w/index.php?title=subroutine&action=edit&redlink=1) returns, [branching](https://en.wikichip.org/w/index.php?title=branching&action=edit&redlink=1), [conditional](https://en.wikichip.org/w/index.php?title=conditional&action=edit&redlink=1), and general purpose I/O. However since there are no built-in support for memory or addressing, they have to be dealt with externally, possibly with some glue chips.

# ISA

Main article: [MC14500 ISA](https://en.wikichip.org/wiki/motorola/mc14500/isa)

The MC14500B has a single register (the result register) and supports 16 different operations.

# Documents

[Motorola MC14500B Industial Control Unit Handbook](https://en.wikichip.org/wiki/File:Motorola_MC14500B_Industial_Control_Unit_Handbook.pdf)

# See also

[SBA](https://en.wikichip.org/wiki/general_instrument/sba)

# References

Yubiao, He. Current situation of the development and manufacture of vary large scale integrated devices in China. No. FTD-ID (RS) T-0256-88. FOREIGN TECHNOLOGY DIV WRIGHT-PATTERSON AFB OH, 1988.

# Links

[Original Link on WikiChip.org](https://en.wikichip.org/wiki/motorola/mc14500)

http://www.brouhaha.com/~eric/retrocomputing/motorola/mc14500b/

https://unimplementedtrap.com/mc14500b-1-bit-computer

https://github.com/nicolacimmino/PLC-14500

https://www.heinpragt.nl/?p=2749

https://www.heinpragt.nl/?p=2751

https://en.wikipedia.org/wiki/Motorola_MC14500B

https://forum.vcfed.org/index.php?threads/1-yes-one-bit-computer-mc14500b.5371/

https://hackaday.io/project/181025-reimplementing-a-1-bit-cpu

https://blog.adafruit.com/2021/06/11/a-one-bit-processor-explained-the-vintage-mc14500b-vintagecomputing-kenshirriff/

https://hackaday.com/tag/mc14500/

https://dzen.ru/a/ZXgCtRBKNQC6xzVP

https://translated.turbopages.org/proxy_u/en-ru.ru.06af8df1-66f15a74-698b4de1-74722d776562/https/www.minecraftforum.net/forums/archive/alpha/alpha-survival-single-player/816385-my-1-bit-beta-cpu

https://www.youtube.com/watch?v=3nwmBgD09t8

GAL http://www.nedopc.org/forum/viewtopic.php?t=9951

https://github.com/dvarkin-ru/GAL14500

https://hackaday.io/project/176846-gal14500

https://www.rlocman.ru/review/article.html?di=147722

https://github.com/GeraldWodni/ladder-14500
