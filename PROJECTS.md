# Project notes

The short profile is [README.md](README.md). This file keeps the longer write-ups.

# Wenjie Luo · 罗文杰

**Agentic AI product & evaluation × transport engineering**
NUS MSc Civil Engineering (Transport), graduating Jan 2027 · Singapore

交通工程出身，做 Agent 产品和评测。一句话主张：**硬数字交给确定性工具，模型只做它擅长的部分，高风险动作必须有人点头——而判断模型放没放对位置，只能看闭环，不能看损失。**

[Site](https://luoaini1213.github.io) · [English](https://luoaini1213.github.io/en.html) · [Seven-role CV library / 七赛道简历](https://luoaini1213.github.io/resumes/) · e1576499@u.nus.edu · wenjiluo7@gmail.com

[Run the projects / 运行命令与依赖](RUNNABLE_PROJECTS.md) — local demos, reproducible reports and full-experiment requirements.

*Selected engineering and AI projects, with runnable demos and dated experiment records.*

---

## Selected work

### [Civil Buddy](https://github.com/LUOaini1213/civil-buddy) — agentic AI workspace for engineering

`NL → agent routing → deterministic tools → HITL → evaluation`

A workbench for civil, construction and tender work. One engine is measured: container packing. The other 65 job-post skills are procedures the model drafts against, not engines.

- Coordinates, container counts and prices come from the packing tool; the model never writes them
- Qualification, bids and disk writes need a typed human confirmation
- [Archived evaluation](https://github.com/LUOaini1213/civil-buddy/blob/main/docs/eval/fanout16x8-2026-09-02/rollup.md): all 128 runs complete (16 cargo variants of 2 public samples × 8 rounds). The cargo fits in 71 of them; the other 57 return `can_fit=False` for a person to revise. This is a stability check on two public instances, not a benchmark on real shipments, and CI runs a 2×1 offline slice
- Policy engine and failure recovery: refuse with a reason → retry → degrade with an audit trail → stop at the cost limit

[Download a trial build (Releases)](https://github.com/LUOaini1213/civil-buddy/releases) · [one-page PRD with acceptance table](https://github.com/LUOaini1213/civil-buddy/blob/main/docs/civil-buddy/prd-pack-ship.md)

![Civil Buddy workbench](https://raw.githubusercontent.com/LUOaini1213/civil-buddy/main/docs/assets/workbench.png)

### [NAVSIM ability ladder](https://github.com/LUOaini1213/navsim-ability-ladder) — what caps planning scores

Planners that see different inputs, scored on the full NAVSIM `navtest` split: 12,146 scenes from 44 driving sessions, one metric cache, learned models trained on navtrain (103,288 scenes), three seeds per cell. Intervals below resample whole driving sessions.

- On the rule planner, adding the map centerline gains +0.296 PDMS [+0.233, +0.356]; adding ground-truth boxes with a brake gains +0.040 [+0.028, +0.051]. Information and control law change together there, so the ratio is not a causal value of map against objects
- Once a learned planner has the map, adding ground-truth boxes lowers the score by 0.041 [−0.067, −0.016], while the open-loop loss barely moves (0.290 → 0.295). Two Singapore sessions carry 54% of that penalty
- A learned speed profile on the map centerline beats the hand-written speed law in every seed (+0.028 / +0.033 / +0.032). Letting the model draw the path as well does not reproduce across seeds
- Open-loop error does not pick the best model: its rank correlation with PDMS is −0.83 over nine map-conditioned runs and −0.64 over the seven competitive ones
- The pipeline reproduces the published baselines: ConstantVelocity 20.7 (paper 20.6), official EgoStatusMLP 65.5 / 67.4 / 66.3 (paper 66.4 ± 0.9), Human 94.6 (paper 94.8)

### GPU & systems

[**cuda-fused-layernorm**](https://github.com/LUOaini1213/cuda-fused-layernorm) — a fused residual-add + LayerNorm kernel hand-written in CUDA C++ (NVRTC), ported from Triton and compared on one T4 over 12 shape and dtype cases. The median speedup over eager is 1.341× for Triton and 1.087× for the CUDA port; the port is slower than Triton in all 12 cases (median 0.812×, best 0.997×). Both use fixed launch settings, and why Triton wins is still open. The recorded error columns were measured with an argument-packing bug, since fixed, and wait for a GPU rerun.

[**vllm-sm75-throughput**](https://github.com/LUOaini1213/vllm-sm75-throughput) — vLLM on a GTX 1650 (sm_75, no tensor cores) loses 10.9× throughput between one and two concurrent requests. An fp16 matrix multiply shows the same step: 99.5 → 4.3 GiB/s from M=1 to M=2. The same script on a T4, which keeps its tensor cores, gives 106.7 → 88.1 (0.83×). Missing tensor cores are the leading explanation; library and driver versions also differ between the two runs. Reported upstream as [pytorch#195716](https://github.com/pytorch/pytorch/issues/195716) and [vllm#54950](https://github.com/vllm-project/vllm/issues/54950).

[**fp16x3-transformer**](https://github.com/LUOaini1213/fp16x3-transformer) — FP32-class accuracy from FP16 tensor cores with compensated arithmetic. Over three T4 sessions the median speedup is 2.875× against the unchanged competition FP32 reference, with 117/117 accuracy checks passing (largest error 9.83e-6). The compensated matrix multiply accounts for the step from 2.30× to 2.83× in the September ablation. Measured for inference on a T4 only. [Results, sources and limits](https://github.com/LUOaini1213/fp16x3-transformer#what-the-measurements-support).

### [LLM judge experiments](https://github.com/LUOaini1213/llm-eval-experiments) — how to grade LLM answers with LLM judges

An A/B test fixed in advance: five local 3–4B judges and their juries on 400 answers whose correctness is known. One judge with a reference answer scores 93.2% [90.8, 95.5], the highest of all the pipelines. The planned comparison was a five-judge majority vote against the judge that led the pilot: 86.8% against 84.5%, 2.2 points, not significant (p = 0.078; [−0.25, 4.98] when whole questions are resampled). Without a reference answer that jury passed 65.3% of the wrong answers. The repo also audits 360 items of Project Moonshot's Singapore datasets, generates Singapore bus questions with exact answers, and runs IMDA's Starter Kit tests on my own RAG app. [Cluster report](https://github.com/LUOaini1213/llm-eval-experiments/blob/main/results/e1/cluster_sensitivity.md).

### TikTok TechJam 2026 — four tracks, submitted 1 Sep; none placed

- [Track 1 · Glass Box](https://github.com/LUOaini1213/track1): every agent run becomes a span waterfall, key-like strings are redacted before storage, and finished traces reach an OTLP collector through a durable outbox. Built on the official starter. Delivery recovers after HTTP 503, a timeout and a killed process; the outbox raises the p95 cost of persisting 100 spans from 2.1 to 12.1 ms. Single-user proof of concept. [Recovery and overhead record](https://github.com/LUOaini1213/track1/blob/main/docs/OTLP_DELIVERY.md)
- [Track 2 · RecAgent](https://github.com/LUOaini1213/recagent-techjam2026-track2): Claude proposes each hypothesis, writes the code and reads the official evaluator over 23 scored iterations. Test 0.6015 against the organisers' FM baseline at 0.5946
- [Track 3 · fp16x3](https://github.com/LUOaini1213/fp16x3-transformer): see GPU & systems above
- [Track 4 · ByteSize](https://github.com/LUOaini1213/track4): three hand-set rules decide whether the shopping agent asks or recommends. On 800 unseen sessions they turn 612 rank-1 recommendations into 672 with no loss in hit rate, for slightly longer dialogues (2.71 → 2.90 turns). No model calls

### [EDA Copilot](https://github.com/LUOaini1213/eda-copilot) — flow Q&A over OpenROAD/ORFS that asks instead of guessing

Offline question answering over the OpenROAD / ORFS scripts and docs plus the reports of one RTL→GDSII run I executed (nangate45/gcd). Answers are retrieved passages cited to file and line; there is no model behind them. When a question leaves out what decides the answer (setup or hold, which run), it stops with one of 7 reason codes: 12/12 stop cases stop with the right code, and Hit@5 is 22/23 on 23 retrieval cases. With the guard off all 12 are answered anyway, each with a citation, which is why the guard exists. I wrote all 35 cases and tuned the guard on them; on 20 questions kept out of tuning it gets 14. From the run itself: TNS −7.18 against WNS −0.16 (violations spread over many paths), with timing buffers at 18.7% of standard-cell area.

### [Counterask](https://github.com/LUOaini1213/counterask-webmcp) — a storefront whose tools ask back · [live](https://luoaini1213.github.io/counterask-webmcp/)

Built for The WebMCP Challenge: a one-page menswear store on 9,901 real products (Amazon Reviews 2023) whose `search_products` tool returns **a question** whenever answering would be a guess. Checkout is a form only a person can submit. No server, no model, zero tokens; checked on Chrome 152 with WebMCP enabled. The store parses the whole sentence an agent relays: budget, refusals and stated attributes. On the same 800 generated sentences, adding the parser raises Hit@10 from 0.793 to **0.999**; refusals read as requirements fall from 100% to 0 and broken budgets in the top 10 from 31% to 0. The current code on a rebuilt index scores 0.993, and 0.991 on phrasings the parser was not tuned on. The benchmark shopper is simulated from product records, and one product in five has a price. Teammate Cui Zixuan's independent implementation lives on the [`cuizi-rewrite`](https://github.com/LUOaini1213/counterask/tree/cuizi-rewrite) branch of the sibling repo; five of its ideas were folded back in.

### [RepostGuard](https://github.com/LUOaini1213/tiktok-techjam-2026-track5) — AI-image detection scored on the repost, not the original

What circulates is rarely the original, so the evaluation runs on images after compression, thumbnails, blur, noise and crops. A CPU-only detector: frozen CLIP and DINOv2-small features plus hand-written forensic statistics, a calibrated linear head and a three-way decision (likely AI, needs review, low signal). On the latest sealed test (384 originals under 19 conditions) the mean AUC is **0.904**: 0.989 on fresh SID images and 0.820 on a generator it had never seen. The shipped policy flags none of 192 real originals, sends 87.2% of views to review and flags 15.0% of AI views by itself. **Built against the TechJam Track 5 brief and never submitted — not a competition entry.**

### [LP / MIP from scratch](https://github.com/LUOaini1213/lp-mip-from-scratch) — the model matters more than the solver

A modelling layer, two-phase tableau simplex, branch and bound and Gomory fractional cuts on NumPy, every answer cross-checked against HiGHS. The same fleet problem written two ways: the assignment model closes in **one node**, while big-M needs **21–31 nodes** for the same answer because its bound drops from 3.0 to 1.0. Tightening big-M from 10,000 to each variable's own capacity moves the bound from 1,086.54 to 970.51 and the tree from 19 nodes to 5. Dantzig pricing cycles on Beale's example (stopped at 203 iterations) where Bland finishes in 9. Cuts close 3 of 4 knapsacks at the root and grow the fourth tree from 29 to 31 nodes; cut validity is checked by enumerating all 5,376 integer points. Toy sizes, and 43.5× slower than HiGHS on a dense 80×120 LP. Written in September 2026; it corresponds to no past coursework or job, and column generation is not implemented.

### [campus-bus-routing](https://github.com/LUOaini1213/campus-bus-routing) — time-dependent shortest paths, checked four ways

Routing for a campus shuttle on a synthetic 23-node / 58-edge network. Heap Dijkstra, A\*, a pruned search and brute force each match the reference on **600 of 600** queries. A heap cannot show its advantage at 23 nodes, so it was measured on grids: **1.56× at 100 nodes, 17.03× at 4,900**. HTTP p99 is 0.564 ms for one client, 25.6 ms for 16 keep-alive clients and 18.2 ms for 16 fresh connections, after a half-second tail was traced to a listen backlog of 5. **A September 2026 rebuild, not the 2024 original**: the source traces were never archived, the network and speed history are synthetic, and the repo does not reproduce the figures once quoted from that work.

### [CE5001 — flood-resilient bus network](https://luoaini1213.github.io/#proj-ce5001) — evaluation / research

200 simulation runs with paired seeds, rule agents vs LLM agents on flooded multimodal networks (DEM + SUMO; 793 service-direction pairs, 5,201 stops). Marina (H=2.5 m, GPS-off): the rule policy reduced mean resilience-loss area (RTA) **62.2%** versus no rerouting. [Report PDF](https://luoaini1213.github.io/files/CE5001_report.pdf)

### Course projects and data

- [**CE5212 — LLM as approver**](https://github.com/LUOaini1213/ce5212-llm-coordinator): rules propose, the model only says yes or no. In the logged run 137 of 180 ticks (76%) had no candidate and never reached the model; it approved all 43 that did, so the log measures the fast path, not the gate's judgement. Waiting for the model inside the simulation loop cost bus riders 2.2 minutes door to door, nearly all on the Bus 95 leg
- [**CE5203 — AYE weaving section**](https://github.com/LUOaini1213/ce5203-aye-weaving) (group project): YOLOv11 counts at four points and a SUMO model with ramp metering and variable speed limits, rerun over six seeds. Ramp metering cuts time loss on the modelled road by 48–55% at peak; once the delay of vehicles held before entry is added, no strategy beats doing nothing in every seed. The 22.7% cut in the original course report does not reproduce
- [**malaysia-auto-ask**](https://github.com/LUOaini1213/malaysia-auto-ask): 1,436,804 official car registrations through Python checks and a single-node HDFS / Hive / YARN run into 1,536 aggregates, served read-only from MySQL; Hive, an independent Python pass and MySQL agree on all of them. The older ask-the-data demo runs on synthetic numbers and stops when a question is ambiguous (22 of 30 answered, 8 stopped)

---

## Stack

**AI / product:** agent workflows · LLM evaluation · HITL · tool calling · guardrails · PRD / acceptance
**Engineering:** Python · PyTorch · CUDA C++ (NVRTC) · Triton · vLLM · FastAPI · TypeScript · Rust · SUMO · OpenROAD/ORFS · WebMCP · SQL
**Domain:** transport engineering · construction workflows · tendering
