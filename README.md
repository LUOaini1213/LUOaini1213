# Wenjie Luo · 罗文杰

**Trained in civil and transport engineering, I build software: AI tools and data analysis for construction, transport and logistics.**<br>
土木交通出身，也写软件：给施工、交通和物流做 AI 工具和数据分析。

NUS MSc in Civil Engineering (Transport), graduating January 2027 · Singapore

In my tools, code computes the numbers, a model routes the request and explains, and a person approves what matters. Then I measure whether that works.

[Website](https://luoaini1213.github.io/en.html) · [中文网站](https://luoaini1213.github.io) · **[All 111 projects by field](ALL_PROJECTS.md)** · e1576499@u.nus.edu · wenjiluo7@gmail.com

## Civil Buddy

An AI workbench for civil, construction and tender work. Give it a tender and a panel list: it reads the logistics clauses, plans the containers, and ties each sentence of the reply to a clause and a number from the plan. What it cannot work out goes to a person.

**3rd place, SME category, NUS-ISS Show Me Your Agents Hackathon 2026.** A team award for the [façade-contractor version](https://github.com/LUOaini1213/civil-buddy-sme), built by Team Mintang, which I led.

<a href="https://github.com/LUOaini1213/civil-buddy"><img src="assets/civil-buddy.png" alt="Civil Buddy result page after the panel list changed: 30 pieces, 13,920 kg, three 40HQ containers. A yellow box says what changed since the earlier list and which sentences of the reply to check again" width="100%"></a><br>
<sub>The built-in example, a made-up tender and panel list: the list grew from 24 to 30 panels, and five sentences of the reply have to be checked again.</sub>

- Code computes where each crate goes and how many containers are needed. The model does not calculate them.
- When a high-risk job role such as structure or safety is selected, nothing is saved until a person confirms.
- In 128 archived packing runs, every run finishes and the cargo fits in 71. In the other 57 at least one piece is wider than the container when laid flat, so they go back to a person. The inputs are two small public samples with one piece of each item, not real shipments.

[Code](https://github.com/LUOaini1213/civil-buddy) · [Façade version](https://github.com/LUOaini1213/civil-buddy-sme) · [Try it on Windows](https://github.com/LUOaini1213/civil-buddy/releases/latest) (unzip and double-click, nothing to install) · [One-page product brief](https://github.com/LUOaini1213/civil-buddy/blob/main/docs/civil-buddy/prd-pack-ship.md) (in Chinese)

## Transport and civil engineering · 交通与土木

<table>
<tr>
<td width="33%" valign="top">
<a href="https://luoaini1213.github.io/sg-bus-network-monitor/"><img src="assets/bus-network.jpg" alt="Map of Singapore with bus links coloured by scheduled buses per hour"></a><br>
<b><a href="https://github.com/LUOaini1213/sg-bus-network-monitor">Bus network monitor</a></b> · <a href="https://luoaini1213.github.io/sg-bus-network-monitor/">open live</a><br>
Shared roads, demand and arrival times. At 41 stops on three main roads, predicted arrivals are off by 42 seconds on average when the bus is under 2 minutes away, and by 104 at 10 to 20 minutes. Actual arrivals are inferred from the same feed.
</td>
<td width="33%" valign="top">
<a href="https://github.com/LUOaini1213/bridge-bim"><img src="assets/bridge-bim.jpg" alt="3D model of a curved precast girder bridge"></a><br>
<b><a href="https://github.com/LUOaini1213/bridge-bim">Curved bridge BIM</a></b><br>
A fictional highway bridge from road alignment to IFC 4.3: 1,470 elements, an erection schedule and 32 checks. Teaching-level.
</td>
<td width="33%" valign="top">
<a href="https://luoaini1213.github.io/ifcsg-precheck/"><img src="assets/ifc-precheck.png" alt="Report page listing passed checks, errors, warnings and filled values of a building model"></a><br>
<b><a href="https://github.com/LUOaini1213/ifcsg-precheck">IFC pre-check</a></b> · <a href="https://luoaini1213.github.io/ifcsg-precheck/">example report</a><br>
Checks that a building model carries the data asked for in Singapore submissions and fills in what the model already implies. Not a code-compliance check.
</td>
</tr>
</table>

Also: [Bus priority on one arterial](https://github.com/LUOaini1213/sg-bus-priority-sumo) · [Tunnel settlement screening](https://github.com/LUOaini1213/sg-tunnel-settlement-assessment) · [Coastal flood map](https://github.com/LUOaini1213/sg-coastal-inundation) ([live](https://luoaini1213.github.io/sg-coastal-inundation/)) · [Night road works in stages](https://github.com/LUOaini1213/sg-road-works-staging) · [Highway assist tests](https://github.com/LUOaini1213/r171-dcas-highway-assist)<br>
**[All 49 in transport and civil engineering →](ALL_PROJECTS.md#transport)**

## AI and product · AI 与产品

<table>
<tr>
<td width="33%" valign="top">
<a href="https://github.com/LUOaini1213/llm-eval-experiments"><img src="assets/judges.png" alt="Bar chart, answers graded correctly of 400: one judge with a reference answer 93.2%, three judges with it 92.5%, one judge without it 60.0%, three judges without it 57.8%"></a><br>
<b><a href="https://github.com/LUOaini1213/llm-eval-experiments">LLM judge experiments</a></b><br>
Five small models grade 400 answers with known truth. No jury clearly beat the best single judge that had a reference answer.
</td>
<td width="33%" valign="top">
<a href="https://github.com/LUOaini1213/track1"><img src="assets/glass-box.png" alt="Timeline of one agent run with model calls, tool calls and policy checks"></a><br>
<b><a href="https://github.com/LUOaini1213/track1">Glass Box</a></b><br>
Every agent run as a timeline, with known secret patterns masked and trace delivery that resumes after a crash. Proof of concept on a competition starter.
</td>
<td width="33%" valign="top">
<a href="https://luoaini1213.github.io/counterask-webmcp/"><img src="assets/counterask.png" alt="A search for belt answered with a question: what material are you after?"></a><br>
<b><a href="https://github.com/LUOaini1213/counterask-webmcp">Counterask</a></b> · <a href="https://luoaini1213.github.io/counterask-webmcp/">open live</a><br>
A shop that asks back instead of guessing. On test sentences written by language models that had never seen it, the right product is in the top ten 92% of the time.
</td>
</tr>
</table>

Also: [Driving scene in 3D](https://github.com/LUOaini1213/driving-3dgs) ([live](https://luoaini1213.github.io/driving-3dgs/)) · [fp16x3 Transformer](https://github.com/LUOaini1213/fp16x3-transformer) · [NAVSIM ability ladder](https://github.com/LUOaini1213/navsim-ability-ladder) · [Workplace assistant](https://github.com/LUOaini1213/workplace-ai-assistant) · [Ask the bus map](https://github.com/LUOaini1213/sg-transit-geo-assistant)<br>
**[All 26 in AI and product →](ALL_PROJECTS.md#ai)**

## Data and logistics · 数据与物流

<table>
<tr>
<td width="33%" valign="top">
<a href="https://luoaini1213.github.io/sg-logistics-resilience-monitor/"><img src="assets/logistics-stress.png" alt="Daily alert level from 2020 to 2026 with known disruptions marked"></a><br>
<b><a href="https://github.com/LUOaini1213/sg-logistics-resilience-monitor">Logistics stress monitor</a></b> · <a href="https://luoaini1213.github.io/sg-logistics-resilience-monitor/">open live</a><br>
17 early signals from public data, back-tested on 8 disruptions: 0.79 false alarms per signal per year in the 2023 to 2026 test period. Data to October 2026.
</td>
<td width="33%" valign="top">
<a href="https://github.com/LUOaini1213/global-logistics-ops"><img src="assets/slotting.png" alt="Bar chart, warehouse walking saved by better slotting: 49.4% on synthetic orders, 23.0% on real orders"></a><br>
<b><a href="https://github.com/LUOaini1213/global-logistics-ops">Warehouse and stock policy</a></b><br>
Better slotting saves 23% of walking on real orders, compared with random placement. Synthetic orders promised 49%.
</td>
<td width="33%" valign="top">
<a href="https://luoaini1213.github.io/manufacturing-planning-agent/"><img src="assets/replanning.png" alt="Replay page: a machine stops, keep the work already done"></a><br>
<b><a href="https://github.com/LUOaini1213/manufacturing-planning-agent">Replanning after a machine stops</a></b> · <a href="https://luoaini1213.github.io/manufacturing-planning-agent/">open live</a><br>
Freeze finished work, compare plans, confirm. A solver plans and a simulation replays it. Small synthetic example.
</td>
</tr>
</table>

Also: [Car registration warehouse](https://github.com/LUOaini1213/malaysia-auto-ask) · [Traffic data lakehouse](https://github.com/LUOaini1213/sg-traffic-lakehouse) · [Delivery routing](https://github.com/LUOaini1213/delivery-vrptw) · [Berth and crane planning](https://github.com/LUOaini1213/port-berth-crane-scheduling) · [Battery life prediction](https://github.com/LUOaini1213/battery-early-warning)<br>
**[All 26 in data and logistics →](ALL_PROJECTS.md#data)**

## More

[Three worked cases](https://luoaini1213.github.io/cases/en.html) · [Longer notes on selected projects](PROJECTS.md) · [How to run them](RUNNABLE_PROJECTS.md)

Python · SQL · TypeScript · Rust · C++ · PyTorch · FastAPI · DuckDB · SUMO · IFC and Rhino · Power BI
