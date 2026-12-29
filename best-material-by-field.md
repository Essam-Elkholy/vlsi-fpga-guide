# Best Material by Field

[Home](README.md) · [People index](index.md)

Use this page if you are following a roadmap and want to know **where to study each topic**. It has 93 sources from the [main index](index.md).

## How to Read This Page

- **Order:** Material only: how deep, complete and useful it is for learning. Followers and job titles do not count here.
- **Different from the score:** The [scores](scoring.md) also include experience and engagement, so the order is not the same.
- **Links:** Each name opens the material itself where possible.
- **Access and Level:** These are guides. Check the page before you pay or enrol.
- Fields with fewer strong sources have shorter lists.

## Contents

| Field | Sources |
|---|---|
| [RTL and FPGA Design](#rtl-and-fpga-design) | 20 |
| [Design Verification](#design-verification) | 16 |
| [Physical Design, STA and RTL-to-GDSII](#physical-design-sta-and-rtl-to-gdsii) | 15 |
| [Design for Test (DFT)](#design-for-test-dft) | 6 |
| [Open-Source Silicon and EDA](#open-source-silicon-and-eda) | 8 |
| [Analog, Mixed-Signal and RF](#analog-mixed-signal-and-rf) | 15 |
| [PCB Design](#pcb-design) | 6 |
| [Semiconductor Industry](#semiconductor-industry) | 7 |

## RTL and FPGA Design

**Suggested path:** Harris (digital logic) → Henry Wong (practice) → Bruno Levy (build a CPU) → Dan Gisselquist (AXI and formal) → Clifford Cummings (CDC and FIFOs)

| # | Who | What you learn | Type | Access | Level |
|---|---|---|---|---|---|
| 1 | [Sarah Harris and David Harris](https://pages.hmc.edu/harris/ddca/ddcarv.html) | Digital design and computer architecture: slides, labs, videos and HDL code | Course material | Free | Beginner |
| 2 | [Onur Mutlu](https://www.youtube.com/@onurmutlulectures) | Full university lectures, from logic gates to modern processors | Video course | Free | Beginner to advanced |
| 3 | [Henry Wong](https://hdlbits.01xz.net/wiki/Main_Page) | HDLBits: short Verilog exercises checked in the browser | Practice | Free | Beginner |
| 4 | [Indranil Sengupta](https://nptel.ac.in/courses/106105165) | Hardware Modeling using Verilog, an 8-week course | Video course | Free | Beginner |
| 5 | [Russell Merrick](https://www.youtube.com/@Nandland) | Verilog, VHDL and first FPGA projects | Tutorials | Free | Beginner |
| 6 | [Dan Gisselquist](https://zipcpu.com/tutorial/) | Verilog with formal verification, then AXI and CDC | Tutorials | Free | Intermediate |
| 7 | [Clifford E. Cummings](https://www.paradigm-works.com/technical-library) | Classic papers on CDC, asynchronous FIFOs, resets and FSMs | Papers | Login may be needed | Advanced |
| 8 | [Bruno Levy](https://github.com/BrunoLevy/learn-fpga) | From a blinking LED to a RISC-V CPU, step by step | Project course | Free | Beginner to intermediate |
| 9 | [Steve Hoover](https://github.com/stevehoover/LF-Building-a-RISC-V-CPU-Core-Course/blob/main/course.md) | Build a RISC-V CPU core in the browser | Online course | Free | Beginner to intermediate |
| 10 | [Simon Southwell](https://github.com/wyvernSemi/Articles) | Long articles on PCIe, co-simulation and processor design | Articles | Free | Advanced |
| 11 | [Ryan Kastner](https://kastner.ucsd.edu/hlsbook/) | Parallel Programming for FPGAs, a complete HLS book | Book | Free | Advanced |
| 12 | [Charles Eric LaForest](https://fpgacpu.ca/) | Reusable design elements with explained code | Code library | Free | Intermediate |
| 13 | [Greg Stitt](https://stitt-hub.com/) | SystemVerilog and VHDL tutorials from university teaching | Tutorials | Free | Intermediate |
| 14 | [Will Green](https://projectf.io/) | FPGA graphics, maths and memory in Verilog | Tutorials | Free | Intermediate |
| 15 | [Eli Billauer](https://www.01signal.com/) | Timing constraints, clocking, resets and CDC | Guides | Free | Intermediate |
| 16 | [Janakiraman V.](https://nptel.ac.in/courses/108106158) | Digital IC Design, from transistors to arithmetic circuits | Video course | Free | Intermediate |
| 17 | [Jonas Julian Jensen](https://vhdlwhiz.com/) | VHDL from the basics to testbenches | Tutorials | Free and paid | Beginner |
| 18 | [Kuruvilla Varghese](https://nptel.ac.in/courses/117/108/117108040/) | Digital System Design with PLDs and FPGAs | Video course | Free | Intermediate |
| 19 | [Adam Taylor](https://www.hackster.io/adam-taylor) | Real FPGA projects with write-ups | Projects | Free | Intermediate |
| 20 | [Zhiru Zhang](https://www.csl.cornell.edu/courses/ece6775/index.html) | High-level synthesis slides and labs | Course material | Free | Advanced |

## Design Verification

**Suggested path:** Subbu (SystemVerilog) → John Aynsley (first UVM testbench) → Keisuke Shimizu (UVM in depth) → Ben Cohen (assertions) → Ashish Darbari (formal)

| # | Who | What you learn | Type | Access | Level |
|---|---|---|---|---|---|
| 1 | [John Aynsley](https://www.doulos.com/knowhow/video-gallery/) | Easier UVM: videos, coding guidelines and a code generator | Video course | Free | Beginner to intermediate |
| 2 | [Ray Salemi](https://blogs.sw.siemens.com/verificationhorizons/author/raysalemi) | Python for Verification series; author of The UVM Primer | Articles and book | Free articles, paid book | Beginner to intermediate |
| 3 | [Subbu](https://www.systemverilog.io/) | SystemVerilog, assertions, formal and DDR explained in depth | Tutorials | Free | Beginner to advanced |
| 4 | [Ben Cohen](https://systemverilog.us/) | SystemVerilog Assertions papers and guides | Papers and books | Free papers, paid books | Intermediate to advanced |
| 5 | [Keisuke Shimizu](https://cluelogic.com/author/keisuke/) | UVM Tutorial for Candy Lovers, 36 parts | Tutorials | Free | Intermediate |
| 6 | [Kumar Khandagle](https://www.udemy.com/user/kumarkhandagle/) | SystemVerilog, UVM and RTL, with many projects | Online courses | Paid | Beginner to advanced |
| 7 | [Tudor Timisescu](https://blog.verificationgentleman.com/) | Advanced UVM, SVA and testbench architecture with code | Blog | Free | Advanced |
| 8 | [Ashok B. Mehta](https://www.udemy.com/course/systemverilog-assertions-language-and-applications/) | SystemVerilog Assertions and functional coverage from scratch | Online course | Paid | Beginner to intermediate |
| 9 | [Ashish Darbari](https://www.axiomise.com/formal-verification-blogs/) | Practical formal verification | Blog and courses | Free blog, paid courses | Intermediate to advanced |
| 10 | [Philipp Wagner](https://github.com/cocotb/cocotb/wiki/Further-Resources) | cocotb: verification in Python | Talks and tutorials | Free | Beginner to intermediate |
| 11 | [Harry Foster](https://verificationacademy.com/) | Verification Academy: UVM, coverage and formal | Courses | Login may be needed | Beginner to advanced |
| 12 | [Progyna Khondkar](https://semiengineering.com/author/progyna-khondkar/) | UPF and power-aware verification | Articles | Free | Advanced |
| 13 | [Jim Lewis](https://osvvm.org/) | OSVVM: VHDL verification library and method | Library and guides | Free | Intermediate |
| 14 | [Espen Tallaksen](https://uvvm.org/) | UVVM: structured VHDL testbenches | Library and guides | Free | Intermediate |
| 15 | [Lars Asplund](https://vunit.github.io/) | VUnit: automated unit testing for HDL | Tool and guides | Free | Intermediate |
| 16 | [Erik Seligman](https://shop.elsevier.com/books/formal-verification/seligman/978-0-323-95612-3) | Formal Verification, the standard textbook | Book | Paid | Intermediate to advanced |

## Physical Design, STA and RTL-to-GDSII

**Suggested path:** Adam Teman (full flow) → Puneet Mittal (STA) → Christopher Batten (hands-on tools) → Rob Rutenbar (the algorithms) → an open-source flow such as LibreLane

| # | Who | What you learn | Type | Access | Level |
|---|---|---|---|---|---|
| 1 | [Adam (Adi) Teman](https://www.eng.biu.ac.il/temanad/digital-vlsi-design/) | Complete Digital VLSI Design course, RTL to sign-off | Video course | Free | Beginner to advanced |
| 2 | [Sneh Saurabh](https://nptel.ac.in/courses/108106191) | VLSI Design Flow: RTL to GDS | Video course | Free | Beginner to intermediate |
| 3 | [Christopher Batten](https://www.csl.cornell.edu/courses/ece5745/handouts.html) | Complex Digital ASIC Design: hands-on synthesis and layout | Tutorials | Free | Intermediate |
| 4 | [Rob A. Rutenbar](https://www.coursera.org/learn/vlsi-cad-logic) | VLSI CAD: how the tools work inside | Online course | Coursera terms | Intermediate to advanced |
| 5 | [Puneet Mittal](https://www.vlsi-expert.com/) | STA, parasitics, signal integrity and low power | Articles | Free | Beginner to advanced |
| 6 | [Kunal Ghosh](https://www.vlsisystemdesign.com/blogs/) | STA, physical design and open-source workshops | Blog and courses | Free blog, paid courses | Beginner to intermediate |
| 7 | [Tsung-Wei Huang](https://github.com/tsung-wei-huang/ece5960-physical-design) | Physical design algorithms, with programming work | Course material | Free | Advanced |
| 8 | [Sung Kyu Lim](https://limsk.ece.gatech.edu/book/slides.htm) | Partitioning, floorplanning, placement and routing by example | Slides | Free | Advanced |
| 9 | [Bishnu Prasad Das](https://nptel.ac.in/courses/108107380) | VLSI Physical Design with Timing Analysis | Video course | Free | Intermediate |
| 10 | [Yao-Wen Chang](http://cc.ee.ntu.edu.tw/~ywchang/Courses/EDA/lec1.pdf) | Design automation lecture notes | Lecture notes | Free | Advanced |
| 11 | [Andrew B. Kahng](https://vlsicad.ucsd.edu/) | OpenROAD papers and talks | Papers | Free | Advanced |
| 12 | [Rashid Iqbal](https://chipdesignrashid.github.io/chip-design-website/) | STA, timing sign-off and RTL-to-GDSII lessons | Lessons | Free | Intermediate |
| 13 | [Swasti Pujari](https://ivlsi.com/static-timing-analysis-sta-in-vlsi/) | STA with worked OCV and CRPR examples | Article | Free | Intermediate |
| 14 | [Sanjay Vidhyadharan](https://sanjayvidhyadharan.in/wp-content/uploads/2023/08/Lec-05_STA-1.pdf) | Advanced VLSI Design notes, including STA | Lecture notes | Free | Intermediate |
| 15 | [Ahmed Abdelazeem](https://github.com/abdelazeem201) | Physical design slides and flow scripts | Slides and code | Free | Beginner to intermediate |

## Design for Test (DFT)

**Suggested path:** Ankit (overview) → Santanu Chattopadhyay (full course) → James Chien-Mo Li (ATPG and BIST in depth)

| # | Who | What you learn | Type | Access | Level |
|---|---|---|---|---|---|
| 1 | [James Chien-Mo Li](https://cc.ee.ntu.edu.tw/~cmli/VLSItesting/) | VLSI Testing: fault models, ATPG, BIST and compression | Video course, notes and code | Free | Intermediate to advanced |
| 2 | [Santanu Chattopadhyay](https://nptel.ac.in/courses/117105137) | Digital VLSI Testing: scan, ATPG, BIST and compression | Video course | Free | Beginner to intermediate |
| 3 | [Vishwani D. Agrawal](https://www.eng.auburn.edu/~agrawvd/COURSE/SHORT/Day1.ppt) | Design for Testability: Theory and Practice | Slides | Free | Intermediate |
| 4 | [Santosh Biswas](https://nptel.ac.in/courses/106/103/106103016/) | VLSI Design Verification and Test | Video course | Free | Intermediate |
| 5 | [Virendra Singh](https://www.ee.iitb.ac.in/~viren/Courses/2012/EE709/Lecture1-Introduction.pdf) | VLSI testing and verification lectures | Slides | Free | Intermediate |
| 6 | [Ankit (VLSI with Ankit)](https://vlsiwithankit.substack.com/) | Step-by-step DFT roadmap and weekly posts | Newsletter | Free posts | Beginner |

This field has fewer strong free sources. The [DFT Engineering Blog Series](https://vlsi-praveen.github.io/dft-blog/) is a good extra introduction.

## Open-Source Silicon and EDA

**Suggested path:** Matt Venn (first tapeout) → Frank Gürkaynak (SoC design) → Mohamed Gaber (LibreLane flow)

| # | Who | What you learn | Type | Access | Level |
|---|---|---|---|---|---|
| 1 | [Matt Venn](https://www.zerotoasiccourse.com/) | Zero to ASIC and Tiny Tapeout: make a real chip | Courses and workshops | Paid courses | Beginner to intermediate |
| 2 | [Frank K. Gürkaynak](https://pulp-platform.org/conferences.html) | SystemVerilog and open SoC design lectures | Slides | Free | Intermediate |
| 3 | [Luca Benini](https://pulp-platform.org/conferences.html) | PULP: open RISC-V chips and energy-efficient design | Talks and slides | Free | Advanced |
| 4 | [Claire Wolf](https://github.com/YosysHQ/yosys) | Yosys: open synthesis for FPGA and ASIC | Tool and docs | Free | Intermediate |
| 5 | [Florent Kermarrec](https://github.com/enjoy-digital/litex) | LiteX: build complete SoCs on an FPGA | Tool and docs | Free | Intermediate to advanced |
| 6 | [Tim Edwards](http://opencircuitdesign.com/magic/) | Magic: open layout editor and tutorials | Tool and docs | Free | Intermediate |
| 7 | [Mohamed Gaber](https://github.com/librelane/librelane) | LibreLane: open RTL-to-GDSII flow | Tool and docs | Free | Intermediate |
| 8 | [Matt Liberty](https://www.zerotoasiccourse.com/post/openroad-gui/) | OpenROAD: inspect timing, power and routing | Tool walkthrough | Free | Intermediate |

## Analog, Mixed-Signal and RF

**Suggested path:** Ali Hajimiri (fundamentals) → Ali Sheikholeslami (intuition) → Harald Pretl (hands-on design) → Muhammad Aldacher (PLL, ADC and LDO reading list)

| # | Who | What you learn | Type | Access | Level |
|---|---|---|---|---|---|
| 1 | [Harald Pretl](https://github.com/iic-jku/analog-circuit-design) | Complete analog IC design course with open tools | Course material | Free | Beginner to intermediate |
| 2 | [Ali Hajimiri](https://www.youtube.com/@AliHajimiriChannel) | Full Caltech circuits and analog design courses | Video course | Free | Beginner to advanced |
| 3 | [Ali Sheikholeslami](https://www.eecg.utoronto.ca/~ali/insights.html) | Circuit Insights: short lectures that build intuition | Video lectures | Free | Beginner to intermediate |
| 4 | [Carsten Wulff](https://analogicus.com/aic2026/about/) | Advanced Integrated Circuits: notes, slides and open IP | Course material | Free | Intermediate to advanced |
| 5 | [Behzad Razavi](https://ieeetv.ieee.org/node/132011) | The Analog Mind series and leading textbooks | Articles and books | Mostly paid | Intermediate to advanced |
| 6 | [Boris Murmann](https://github.com/bmurmann/EE628) | gm/ID design method and an open chip course | Course material | Free | Intermediate |
| 7 | [Nagendra Krishnapura](https://nptel.ac.in/courses/108106084) | Analog Circuits | Video course | Free | Beginner to intermediate |
| 8 | [Shanthi Pavan](https://nptel.ac.in/courses/117106148) | Circuit Analysis for Analog Designers | Video course | Free | Intermediate to advanced |
| 9 | [Ali Niknejad](https://rfic.eecs.berkeley.edu/courses/ee242/index.html) | RF and communication circuits | Lectures and slides | Free | Advanced |
| 10 | [Hesham Omran](https://www.youtube.com/playlist?list=PLMSBalys69yzvAKErDt7tT7O-iIKPlOCP) | Analog and digital IC lectures | Video course | Free | Beginner to intermediate |
| 11 | [Muhammad Aldacher](https://github.com/muhammadaldacher#study-material) | Study roadmap: basics, PLL, ADC, LDO, RF and SerDes | Reading list and projects | Free | Beginner to advanced |
| 12 | [R. S. Ashwin Kumar](https://home.iitk.ac.in/~ashwinrs/2024_EE613A.html) | High-frequency analog and mixed-signal circuits | Video course | Free | Advanced |
| 13 | [Aravindhan R](https://analoglayoutartist.github.io/) | Analog layout explained visually | Lessons | Free | Beginner |
| 14 | [Hiu Yung Wong](https://www.youtube.com/playlist?list=PLnK6MrIqGXsIl_b6LzFQgzM2ME4QO9LWK) | High-speed CMOS circuits | Video course | Free | Intermediate |
| 15 | [Tejas Ketkar](https://www.youtube.com/@TejasKetkar) | Circuit intuition and research papers explained | Videos | Free | Intermediate |

## PCB Design

**Suggested path:** Philip Salmony (first boards) → Eric Bogatin (signal integrity) → Robert Feranec (high-speed layout)

| # | Who | What you learn | Type | Access | Level |
|---|---|---|---|---|---|
| 1 | [Philip Salmony](https://www.youtube.com/c/phils94) | PCB and mixed-signal hardware design, start to finish | Videos | Free | Beginner to intermediate |
| 2 | [Robert Feranec](https://www.youtube.com/channel/UCJQkHVpk3A8bgDmPlJlOJOA) | High-speed PCB layout and expert interviews | Videos | Free and paid | Intermediate to advanced |
| 3 | [Eric Bogatin](https://colorado.edu/faculty/bogatin/youtube-videos) | Signal integrity, crosstalk and transmission lines | Videos | Free | Intermediate |
| 4 | [Lukas Henkel](https://www.linkedin.com/in/lukas-henkel-ovt/) | Open-hardware laptop, simulation and power delivery | Posts | Free | Advanced |
| 5 | [Petr Dvořák](https://www.linkedin.com/in/petr-dvorak-hw/) | KiCad tips, plugins and design stories | Posts | Free | Beginner to intermediate |
| 6 | [Kenneth Wood](https://www.youtube.com/@saturnpcbdesign) | PCB calculations and high-speed topics | Videos | Free | Intermediate |

## Semiconductor Industry

| # | Who | What you learn | Type | Access | Level |
|---|---|---|---|---|---|
| 1 | [Jon Y](https://www.youtube.com/@Asianometry) | Chip companies, manufacturing and EDA history | Videos | Free | Beginner |
| 2 | [Dylan Patel](https://newsletter.semianalysis.com/) | Deep analysis of chips, AI hardware and supply chains | Newsletter | Free and paid | Advanced |
| 3 | [Ian Cutress](https://morethanmoore.substack.com) | Processors and chip industry analysis | Newsletter | Free and paid | Intermediate |
| 4 | [Austin Lyons](https://newsletter.chipstrat.com/about) | Chiplets, GPU networking and chip strategy | Newsletter | Free and paid | Intermediate |
| 5 | [Doug O'Laughlin](https://www.fabricatedknowledge.com) | Semiconductor business explained | Newsletter | Free and paid | Intermediate |
| 6 | [Daniel Nenni](https://semiwiki.com) | SemiWiki articles and forum | Articles | Free | Intermediate |
| 7 | [Kumar Priyadarshi](https://techovedas.com/) | Short semiconductor and VLSI explainers | Articles | Free | Beginner |
