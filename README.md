<!-- ✿ ─────────────────────────────────────────────────────────────── ✿ -->
<div align="center">

<!-- Banner height trimmed 180 -> 150: it's forced to width:100%, so on GitHub's
     ~1012px column it scales up ~19% and the wave's soft bottom edge left an
     obvious gap under it. All-lowercase to match the terminal on the site. -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:ffd6e8,50:ffb3d1,100:f9a8d4&height=150&section=header&text=hi,%20i'm%20kaitlyn%20✿&fontSize=42&fontColor=4a2540&fontAlignY=36&desc=ece%20@%20ut%20austin%20·%20prev.%20sde%20intern%20@%20aws&descSize=16&descAlignY=60&descAlign=50" width="100%" />

<!-- "currently:" is baked INTO the svg rather than sitting next to it as bold
     markdown. It has to be: GitHub strips author style attributes, so text in
     the page can't be given the SVG's font (Fira Code), its size (18px), or its
     pink. It renders in GitHub's body font at body size in body color, and no
     amount of markup fixes the mismatch or the word-space gap between a text
     node and an inline image. Inside the SVG, one text element draws the whole
     line, so the alignment problem can't exist. Cost: the prefix retypes each
     loop, which is the right trade for it actually matching.

     width MUST clear the longest line or center=true overflows both edges and
     clips the first character. Fira Code is monospace at 0.6em advance, so the
     math is chars x size x 0.6: the longest line was 63 chars x 18 x 0.6 =
     ~680px, which is why 650 cut the "c" off. 720 leaves ~50px of slack. If you
     add a longer line, re-run that multiplication first. -->
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&pause=1600&color=FFB3D1&center=true&vCenter=true&width=720&height=40&lines=currently%3A%20open%20to%202027%20internships%20%26%20co-ops;currently%3A%20writing%20our%20hyperloop%20pod's%20firmware%20in%20C;currently%3A%20studying%20for%20finals;currently%3A%20updating%20my%20spotify%20playlist" alt="currently: open to 2027 internships & co-ops · writing our hyperloop pod's firmware in C · studying for finals · updating my spotify playlist" />

[![Portfolio](https://img.shields.io/badge/✿_my_portfolio-kaitlynchen.dev-FFB3D1?style=for-the-badge&logoColor=4A2540&labelColor=FFD6E8)](https://kaitlynchen.dev)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-F9A8D4?style=for-the-badge&logo=linkedin&logoColor=4A2540&labelColor=FFD6E8)](https://www.linkedin.com/in/kaitlynychen)
[![Email](https://img.shields.io/badge/say_hi-FFC1DD?style=for-the-badge&logo=gmail&logoColor=4A2540&labelColor=FFD6E8)](mailto:kcitlynychen@gmail.com)

</div>

<!-- No stats/highlights strip here on purpose: it restated the project cards
     below almost verbatim, and a bare metric with a three-word caption reads as
     jargon to anyone who hasn't already seen the resume. The projects section
     makes the same points once, with the context that makes them land. -->

<!-- ✿ ─────────────────────────────────────────────────────────────── ✿ -->

## ✿ about me

**ECE @ UT Austin** (Engineering Honors, computer architecture & embedded systems
track) · **prev. SDE Intern @ AWS**, GenAI Developer Tools · Austin, TX

I work across the stack, **from firmware to AI infrastructure**: STM32 firmware
on a hyperloop pod, and the runtime AI agents use at AWS. I focus on **how data
moves** through a system and **how systems handle failure**.

Lately that's pulled me toward the infrastructure AI runs on, and toward how a
cloud starts to look like an operating system for a whole data center: the same
scheduling, memory, and failure problems from OS, at a much bigger scale.

As a **first-gen student**, I learned early to reverse-engineer systems nobody
explained to me, which turns out to be most of engineering.

<!-- ✿ ─────────────────────────────────────────────────────────────── ✿ -->

## ✿ experience & projects

<!-- One or two lines each, then a link out. This section is a table of contents,
     not the documentation: anyone still reading by the third paragraph was going
     to click through anyway, and anyone who wasn't had already stopped. Full
     write-ups live on the site, engineering detail lives in each repo. -->

> Short version here. **Full write-ups on [kaitlynchen.dev →](https://kaitlynchen.dev)**

<br/>

### 🚄 Texas Guadaloop &nbsp;·&nbsp; *Embedded Software Engineer · Jan 2026 – present*

Writing the firmware for the vehicle control unit (VCU), the hyperloop pod's
brain. Each loop, an STM32F446 reads the latest health flags from 11 nodes on a
500 kbit/s CAN bus, checks failure exits in a fixed priority order, and
broadcasts the pod's state. Each unit turns that state into its own actuation.

- **13-state control state machine** (co-designed in PlantUML). Each fault maps
  to controlled descent, pneumatic brake, or full power-off, and the most severe
  wins when faults overlap. Wait states time out, and the logic is a pure
  function, testable before hardware.
- **Found why our sensor hubs ran at 4.7 Hz against a 100 Hz target** (a 200 ms
  debug delay plus a blocking UART call), then verified 100 Hz on hardware once
  both were gone. Also caught an unbounded index that could overrun the 48-frame
  CAN receive buffer.
- **The state broadcast doubles as a heartbeat** (specified). If it stops, nodes
  pull a hardwired shutdown line and brake without the controller or CAN, and a
  round counter marks stale health flags as failed.
- **CAN ID layout** (co-developed): each unit has action, idle, and data IDs, so
  fault and state-change frames win when frames contend for the bus.

**🏆 The team took 1st in Overall Engineering Design at European Hyperloop Week
2026.**

`C` `STM32F446` `CAN` `FSM design` `PlantUML` `ADC/DMA` `SPI`

<br/>

### 🤖 Amazon (AWS) &nbsp;·&nbsp; *SDE Intern, GenAI Developer Tools · Summer 2026*

Built a TypeScript runtime that adds **Model Context Protocol (MCP)** tool
servers to live agent sessions: it launches each server as a child process,
discovers its tools over stdin/stdout, and routes calls by namespaced tool name.
Unresponsive servers get SIGTERM, then SIGKILL if needed, a relaunch, and their
tools pulled from the session if recovery fails.

Wrote **26 evaluation scenarios** with deterministic state checks for my team's
eval harness. On the same tasks and scoring, the team's existing MCP server alone
reached **22.1%** task success; mine alone reached **78.8%**.

**🏅 People's Choice Award at Amazon's AI Intern Expo.**

`TypeScript` `MCP` `child processes` `IPC (stdio)` `POSIX signals`

<br/>

### 🚗 Texas EcoCar &nbsp;·&nbsp; *Connected & Automated Vehicles · Spring 2026*

Replaced a gain-scheduled PID steering controller with a **Gaussian Process**
model that needs no manual calibration and matches lane tracking at 0.23 m RMSE.
Its prediction variance doubles as a fault detector: an 11,600× spike flags
out-of-envelope driving and falls back to proportional control.

`C/C++` `MATLAB/Simulink` `Python` `Gaussian Process regression`

<br/>

### 🧠 Pintos OS kernel &nbsp;·&nbsp; *Operating Systems · Fall 2026*

Demand-paged virtual memory and user programs for the Pintos teaching kernel, in
C on x86: supplemental page tables, a frame table with clock eviction, swap, and
stack growth, plus 13 validated system calls. User-buffer pages are faulted in
and **pinned before the file-system lock is taken**, so eviction can never pull a
page out from under I/O. *(Course code stays private.)*

`C` `x86` `Virtual memory` `Synchronization` `System calls`

<br/>

### 🐱 Cat Ninja &nbsp;·&nbsp; [`repo →`](https://github.com/kcitlyn/319k-final) &nbsp;*Spring 2026*

A slicing game in bare-metal C/C++ on a TI MSPM0G3507 (ARM Cortex-M0+), on a PCB
I co-built with my lab partner for ECE 319H. **160×128 graphics on a chip with
32 KiB of SRAM**, where a full framebuffer alone would need 40 KiB, so rows draw
straight to the SPI LCD. A 30 Hz timer interrupt paces the main loop, two ST7735
LCDs share one SPI bus, and audio runs at 11 kHz out of a 5-bit DAC.

`C/C++` `TI MSPM0` `ARM Cortex-M0+` `SPI` `ADC` `DAC` `KiCad`

<br/>

### 🐚 yash &nbsp;·&nbsp; *Operating Systems · Fall 2026*

A Unix shell from scratch in C17: fork/exec, redirection, pipes, and process
groups, with `fg`/`bg`/`jobs` job control driven by SIGINT, SIGTSTP, and SIGCHLD.
*(Course code stays private.)*

`C17` `Linux` `Pipes` `Signals` `Process groups`

<br/>

### 🩺 edgedoctor &nbsp;·&nbsp; [`repo →`](https://github.com/kcitlyn/edgedoctor) &nbsp;*(in progress)*

Diagnoses why ML models break or slow down on edge hardware, from the artifacts
deployment tools already produce. v0.1 parses TensorRT and Polygraphy logs and
analyzes ONNX Runtime CPU profiles, down to the first layer where FP32 and INT8
outputs drift apart. Validation on edge hardware is in progress.

`Python` `TensorRT` `ONNX Runtime` `Edge AI`

<br/>

### 👤 TrainYourFace &nbsp;·&nbsp; [`repo →`](https://github.com/kcitlyn/TrainYourFace)

A face-recognition pipeline that runs a liveness check before matching and
**fails closed** when it can't verify one, because my first version greeted a
printed photo of me by name. **0.44 ms median latency** for the liveness stage
(batch size 1, Apple silicon), ISO/IEC 30107-3 metrics in the eval harness, 421
tests. Verified end to end on synthetic data so far.

`Python` `PyTorch` `ONNX Runtime` `CoreML` `OpenCV`

<br/>

### 🎙️ PolyScribe &nbsp;·&nbsp; [`repo →`](https://github.com/kcitlyn/PolyScribe)

[![Stars](https://img.shields.io/github/stars/kcitlyn/PolyScribe?style=flat-square&label=stars&color=FFB3D1&labelColor=FFD6E8)](https://github.com/kcitlyn/PolyScribe/stargazers)
[![Forks](https://img.shields.io/github/forks/kcitlyn/PolyScribe?style=flat-square&label=forks&color=F9A8D4&labelColor=FFD6E8)](https://github.com/kcitlyn/PolyScribe/forks)

Offline speech-to-text and translation across **34 languages and 76 models**.
Nothing leaves the device. Open source under MIT, picked up by users I've never
met.

`Python` `Vosk` `Argos`

<br/>

### 🥇 Ctrl+Meet &nbsp;·&nbsp; [`case study →`](https://github.com/kcitlyn/ctrl-meet) &nbsp;*Summer 2026*

**🏆 1st place at Amazon's intern hackathon, out of 190+ participants**: a
cohort-wide peer vote, then a panel of Amazon L8 directors. Matches interns
across teams with a recommender that scores by Gower similarity and weights each
survey question by its entropy. I wrote the two-sided invite protocol and
calendar booking: 50 of the team's 109 commits and 138 of its 157 tests.

`React` `AWS Lambda` `DynamoDB` `Bedrock` `CDK`

<br/>

### 🌌 Astrarium &nbsp;·&nbsp; *HackTX 2025*

LLM backend that validates every model response and falls back gracefully, so a
flaky model never takes the app down.

`FastAPI` `PostgreSQL` `Next.js`

<br/>

<div align="center">

<br/>

### ✿ there's more on the site ✿

Every project above, written up in full.

[![Portfolio](https://img.shields.io/badge/✿_read_the_full_thing-kaitlynchen.dev-FFB3D1?style=for-the-badge&logoColor=4A2540&labelColor=FFD6E8)](https://kaitlynchen.dev)

</div>

<!-- ✿ ─────────────────────────────────────────────────────────────── ✿ -->

## ✿ my toolbox

<!-- Matches the resume's skills section and the site: about 30 things, all of
     which I can talk through in an interview. -->

<div align="center">

**languages & tools**

<img src="https://skillicons.dev/icons?i=c,cpp,py,ts,linux,git&theme=light" />

`C` · `C++` · `Python` · `ARM assembly` · `Verilog` · `TypeScript` · `GDB` · `Valgrind` · `Git`

**operating systems**

`Linux` · `virtual memory` · `system calls` · `IPC (pipes, signals)` · `semaphores & locks`

**embedded**

`ARM Cortex-M (STM32, TI MSPM0)` · `bare-metal C` · `interrupts` · `DMA` · `ADC` · `CAN bus` · `SPI / UART` · `KiCad` · `logic analyzer` · `oscilloscope`

**ML & AI tooling**

`PyTorch` · `ONNX Runtime` · `MCP` · `LLM evals`

</div>

<!-- ✿ ─────────────────────────────────────────────────────────────── ✿ -->

## ✿ recognition

| | |
|---|---|
| 🏆 | **1st Place, Amazon Intern Hackathon** · out of 190+ participants, chosen by a panel of Amazon L8 directors |
| 🚄 | **European Hyperloop Week 2026, Texas Guadaloop** · 1st, Overall Engineering Design (team award) |
| 🏅 | **People's Choice Award, Amazon AI Intern Expo** |
| 🌸 | **NCWIT Aspirations in Computing** · National Honorable Mention **&** Houston Affiliate Winner |
| 🎓 | **Engineering Honors** + **Engineering Honors Scholarship** · UT Austin Cockrell School |

<!-- ✿ ─────────────────────────────────────────────────────────────── ✿ -->

## ✿ currently

- 🔧 **building**: our hyperloop pod's firmware, in C
- 📚 **studying**: for finals
- 🎧 **updating**: my spotify playlist
- 🌱 **learning**: how LLM inference systems work, and how data moves through the infrastructure under them
- 💌 **looking for**: 2027 internships & co-ops (spring, summer, or fall) in AI infrastructure, ML systems, and systems software

<br/>

<div align="center">

### ✿ let's build something ✿

Recruiting for a 2027 internship or co-op in AI infrastructure or systems?
Email is the fastest way to reach me.

[![Email](https://img.shields.io/badge/kcitlynychen@gmail.com-FFD6E8?style=for-the-badge&logo=gmail&logoColor=4A2540)](mailto:kcitlynychen@gmail.com)
[![Portfolio](https://img.shields.io/badge/kaitlynchen.dev-FFB3D1?style=for-the-badge&logo=vercel&logoColor=4A2540)](https://kaitlynchen.dev)
[![LinkedIn](https://img.shields.io/badge/kaitlynychen-F9A8D4?style=for-the-badge&logo=linkedin&logoColor=4A2540)](https://www.linkedin.com/in/kaitlynychen)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:f9a8d4,50:ffb3d1,100:ffd6e8&height=120&section=footer&text=thanks%20for%20scrolling%20✿&fontSize=20&fontColor=4a2540&fontAlignY=72" width="100%" />

</div>
