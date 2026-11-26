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
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&pause=1600&color=FFB3D1&center=true&vCenter=true&width=720&height=40&lines=currently%3A%20open%20to%202027%20internships%20%26%20co-ops;currently%3A%20designing%20a%20hyperloop%20control%20unit;currently%3A%20studying%20computer%20architecture%20and%20AI%20infrastructure" alt="currently: open to 2027 internships & co-ops · designing a hyperloop control unit · studying computer architecture and AI infrastructure" />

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

### 🤖 Agent tooling at AWS &nbsp;·&nbsp; *SDE Intern, GenAI Developer Tools · Summer 2026*

**More context made the agent worse.** Fetching tools on demand instead of
preloading them cut idle context **70% (58K → 17K tokens)** and scored **7.6
points higher**, because an agent already holding a close-enough tool stops
looking for the right one.

To make on-demand work, I built a self-augmenting **agent runtime**: a proxy that spawns child MCP servers as live
subprocesses, so an agent pulls a tool from a ~4,000-server enterprise registry
and uses it **mid-session with no restart**, hardened against prompt injection and
tool poisoning. A 26-scenario eval suite I wrote took task success from **22% to
79%**. 3 services, 369 tests, warm lookups under 10 ms, plus a serverless
telemetry pipeline (Lambda, CloudWatch) built so observability can never slow or
break a tool call.

**🏅 People's Choice Award at Amazon's AI Intern Expo.**

`TypeScript` `Java` `MCP` `Lambda` `CloudWatch`

<br/>

### 🚄 Texas Guadaloop &nbsp;·&nbsp; *embedded software engineer, hyperloop pod*

Building the vehicle control unit (VCU), the pod's brain: an STM32F446 that reads
a health flag from every unit, decides the pod's state, and broadcasts it over a
500 kbit/s CAN bus. Each unit turns that state into its own actuation.

- **13-state control state machine**, designed in PlantUML, from startup and
  health checks through levitation, precharge, accelerate, coast, and brake.
  Every waiting state has a timeout, so a unit that never answers can't stall the
  pod, and it's a pure function of the latest flags, so it can be tested before
  it ever touches hardware.
- **Failures grouped by severity** into three responses: controlled descent,
  pneumatic brake, or a full power-off. When two fire at once, the more final one
  wins.
- **The state broadcast doubles as a heartbeat.** If the VCU goes quiet, units
  pull a shared hardwired line low and finish the descent and braking on their
  own, with no VCU and no CAN.
- **CAN priority scheme** (co-designed): every unit has an action, idle, and data
  ID, so state changes and faults always win arbitration over heartbeats and raw
  telemetry. Units send 4-bit health flags instead of raw readings, with a round
  counter that separates new data from delayed data.

**🏆 The team took 1st in Overall Engineering Design at European Hyperloop Week
2026.**

`C` `STM32F446` `CAN` `FSM design` `PlantUML` `ADC/DMA` `SPI`

<br/>

### 🩺 edgedoctor &nbsp;·&nbsp; [`repo →`](https://github.com/kcitlyn/edgedoctor) &nbsp;*(in progress)*

Diagnoses why a model fails or degrades when deployed to edge hardware, from
TensorRT build logs, Polygraphy accuracy comparisons, and ONNX Runtime profiles.
v0.1: TensorRT and ONNX Runtime backends working; real-hardware validation in
progress.

`Python` `TensorRT` `ONNX Runtime` `Edge AI` `ML Tooling`

<br/>

### 🐱 Cat Ninja: Fruit Ninja on bare-metal MSPM0 &nbsp;·&nbsp; [`repo →`](https://github.com/kcitlyn/319k-final)

A slicing game in bare-metal C/C++ on a TI
MSPM0G3507 (ARM Cortex-M0+), running on a PCB I designed and soldered myself.
Final project for ECE 319H, built with a lab partner.

**30 Hz game engine with no OS underneath**: an 8-state FSM, two ST7735 LCDs on
one SPI bus, joystick and slide pot on a sequenced ADC, and 11 kHz audio out of
a 5-bit DAC.

`C/C++` `TI MSPM0` `ARM Cortex-M0+` `SPI` `ADC` `DAC` `PCB design`

<br/>

### 🎙️ PolyScribe &nbsp;·&nbsp; [`repo →`](https://github.com/kcitlyn/PolyScribe)

[![Stars](https://img.shields.io/github/stars/kcitlyn/PolyScribe?style=flat-square&label=stars&color=FFB3D1&labelColor=FFD6E8)](https://github.com/kcitlyn/PolyScribe/stargazers)
[![Forks](https://img.shields.io/github/forks/kcitlyn/PolyScribe?style=flat-square&label=forks&color=F9A8D4&labelColor=FFD6E8)](https://github.com/kcitlyn/PolyScribe/forks)

Speech-to-text and translation across **34 languages, 76 models**, running
entirely on your own machine. No cloud, no API keys, nothing leaving the device.

`Python` `Vosk` `Argos`

<br/>

### 👤 TrainYourFace &nbsp;·&nbsp; [`repo →`](https://github.com/kcitlyn/TrainYourFace)

Face recognition that knows when it's being fooled. A liveness model tells a real
face from a photo or a phone screen, and recognition is gated behind it, so
holding up a picture of me doesn't unlock anything.

**Liveness in 0.44 ms** on a 1.0 MB model, 1.3% of a 30 fps frame budget
(ONNX Runtime, CoreML execution provider, Apple M-series), scored with the
ISO/IEC 30107-3 metrics the field actually reports. 421 tests.

`Python` `PyTorch` `ONNX Runtime` `CoreML` `Anti-spoofing` `Edge AI`

<br/>

### 🥇 Ctrl+Meet &nbsp;·&nbsp; [`repo →`](https://github.com/kcitlyn/ctrl-meet)

Cross-team matchmaking for interns flown to a new city and seated on heads-down
teams. A 16-question survey feeds a recommender that weights each question by how
much it actually distinguishes people. Shipped on real AWS behind SSO.

**🏆 Won the entire hackathon, out of 190+ participants.** Cleared a cohort-wide
peer vote, then a panel of Amazon L8 directors picked it as the best build in
the field.

`React` `Lambda` `DynamoDB` `Bedrock` `RAG` `CDK`

<br/>

### 🚗 Texas EcoCar &nbsp;·&nbsp; *ML steering controller for an autonomous vehicle*

Replaced the hand-tuned PID steering controller on UT's autonomous vehicle with a
Gaussian Process model, which needs no manual calibration and reports its own
uncertainty, so the car can tell when it's outside what it was trained on.

`C/C++` `MATLAB/Simulink` `Python` `Controls`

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

<div align="center">

**languages**

<img src="https://skillicons.dev/icons?i=c,cpp,py,java,ts,js,matlab,bash&theme=light" />

`C/C++` · `Python` · `Java` · `TypeScript/JavaScript` · `Verilog` · `MATLAB` · `Assembly (ARM Cortex-M0, LC-3)` · `SQL`

**systems & infrastructure**

<img src="https://skillicons.dev/icons?i=linux,aws,docker,git,cmake&theme=light" />

`Linux` · `OS concepts (IPC, concurrency, memory management)` · `concurrency/multithreading` · `profiling` · `GDB` · `Valgrind` · `AWS Lambda` · `DynamoDB` · `API Gateway` · `CloudWatch` · `CDK` · `serverless` · `distributed systems` · `observability/telemetry`

**embedded & hardware**

<img src="https://skillicons.dev/icons?i=raspberrypi&theme=light" />

`STM32` · `ARM Cortex-M0` · `CAN bus` · `I2C/SPI/UART` · `ADC/DMA` · `real-time systems` · `FSM design` · `timers/interrupts` · `PCB layout` · `KiCad` · `LTSpice` · `datasheet bring-up` · `logic analyzer` · `oscilloscope`

**AI / agentic**

`MCP (Model Context Protocol)` · `LLM agents` · `Bedrock` · `RAG` · `agent evals & benchmarking` · `LLM-as-judge` · `pass@k` · `structured-output validation` · `prompt-injection defense`

**ML / perception**

`PyTorch` · `ONNX Runtime` · `TensorRT` · `CoreML` · `OpenCV` · `INT8 quantization` · `anti-spoofing / PAD` · `Gaussian Process regression` · `system identification`

**web & testing**

<img src="https://skillicons.dev/icons?i=react,nextjs,fastapi,postgres&theme=light" />

`React` · `Next.js` · `FastAPI` · `PostgreSQL` · `REST APIs` · `pytest` · `Vitest` · `CI/CD (GitHub Actions)`

</div>

<!-- ✿ ─────────────────────────────────────────────────────────────── ✿ -->

## ✿ recognition

| | |
|---|---|
| 🏆 | **1st Place, Amazon Internal Hackathon** · winner among 190+ participants |
| 🚄 | **European Hyperloop Week 2026, Texas Guadaloop** · 1st, Overall Engineering Design **&** 1st, Highest Overall Engineering & Research Score (team award, teams from 3 continents) |
| 🏅 | **People's Choice Award, Amazon AI Intern Expo** |
| 🌸 | **NCWIT Aspirations in Computing** · National Honorable Mention **&** Houston Affiliate Winner |
| 🎓 | **Engineering Honors** + **Engineering Honors Scholarship** · UT Austin Cockrell School |

<!-- ✿ ─────────────────────────────────────────────────────────────── ✿ -->

## ✿ currently

- 🔧 **building**: our hyperloop pod's vehicle control unit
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
