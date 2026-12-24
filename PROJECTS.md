# Longer notes on selected projects

The short version is the [front page](README.md). [All projects](ALL_PROJECTS.md) are listed by field, and [commands and requirements](RUNNABLE_PROJECTS.md) have their own page. Every number here comes from the linked repository's default branch, except CE5001, whose numbers come from its report.

## [Civil Buddy](https://github.com/LUOaini1213/civil-buddy) — agentic AI workspace for engineering

`NL → agent routing → deterministic tools → HITL → evaluation`

A workbench for civil, construction and tender work. One engine is measured: container packing. The other 65 job roles follow written procedures, not engines: a program fills in the draft, and the model routes and explains.

- Where each crate goes and how many containers are needed come from the packing tool; the model does not calculate them. Unit prices are only copied from a quote, never computed
- When a high-risk role is selected (structure, geotechnical, safety and others), nothing is saved until a person confirms. Still open: with no role selected, the Agent page of the Rust version leaves it to the model to load one
- [Archived evaluation](https://github.com/LUOaini1213/civil-buddy/blob/main/docs/eval/fanout16x8-2026-09-02/rollup.md): all 128 runs complete (16 cargo variants of 2 public samples × 8 rounds). The cargo fits in 71 of them. In the other 57 at least one piece is wider than the container when laid flat, so they return `can_fit=False` for a person to revise. This is a stability check on two public instances with one piece of each item, not a benchmark on real shipments; CI reruns two of the variants
- Policy engine and failure recovery: refuse with a reason → retry → degrade with an audit trail → stop at the cost limit

[Download a trial build (Releases)](https://github.com/LUOaini1213/civil-buddy/releases), August version, without the packing engine · [one-page PRD with acceptance table](https://github.com/LUOaini1213/civil-buddy/blob/main/docs/civil-buddy/prd-pack-ship.md)

![Civil Buddy workbench](https://raw.githubusercontent.com/LUOaini1213/civil-buddy/main/docs/assets/workbench.png)

## Transport and civil engineering

### [CE5001 — flooded multimodal networks](https://luoaini1213.github.io/en.html#proj-ce5001) — evaluation / research

200 simulation runs on two flooded Singapore districts (DEM + SUMO): five policies, from no rerouting to a cloud model, under 8 conditions with the same 5 seeds. At Marina, with a 2.5 m flood level and no in-car navigation, a simple rule cut resilience loss (RTA) by **62.2%** versus no rerouting. That is the best of the 8 conditions; the others range from 31% lower to 22% higher, and the two model policies cut it by at most 11.5%. Navigation rerouting alone cuts it by 57–77%. These runs had a unit error in the reroute trigger; see the corrigendum at the front of the report. [Report PDF](https://luoaini1213.github.io/files/CE5001_report.pdf)

### [CE5203 — AYE weaving section](https://github.com/LUOaini1213/ce5203-aye-weaving) (group project)

YOLOv11 counts at four points and a SUMO model with ramp metering and variable speed limits, rerun over six seeds. Ramp metering cuts time loss on the modelled road by 48–55% at peak; once the delay of vehicles held before entry is added, it is worse than doing nothing in 5 of 6 peak runs and all 6 off-peak runs, and no other strategy is better in every seed. The 22.7% cut in the original course report does not reproduce

### [campus-bus-routing](https://github.com/LUOaini1213/campus-bus-routing) — time-dependent shortest paths, checked four ways

Routing for a campus shuttle on a synthetic 23-node / 58-edge network. Heap Dijkstra, A\*, a pruned search and brute force each match the reference on **600 of 600** queries. A heap shows no advantage at 23 nodes, so it was compared with a linear scan on generated grids: about **1.6× as fast at 100 nodes and 17× at 4,900**. HTTP p99 is 0.564 ms for one client, 25.6 ms for 16 keep-alive clients and 18.2 ms for 16 fresh connections, after a half-second tail was traced to a listen backlog of 5. **A September 2026 rebuild, not the 2024 original**: the source traces were never archived, the network and speed history are synthetic, and the repo does not reproduce the figures once quoted from that work.

## AI and product

### [LLM judge experiments](https://github.com/LUOaini1213/llm-eval-experiments) — how to grade LLM answers with LLM judges

An A/B test fixed in advance: five local 3–4B judges and their juries on 400 answers whose correctness is known. One judge with a reference answer scores 93.2% [90.8, 95.5], the highest of the 34 pipelines in the main test. A five-judge vote with fitted weights later reached 94.5%, a difference that is not significant. The planned comparison was a five-judge majority vote against the judge that led the pilot: 86.8% against 84.5%, 2.2 points, not significant (p = 0.078; [−0.25, 4.98] when whole questions are resampled). Without a reference answer that jury passed 65.3% of the wrong answers. The repo also audits 360 items of Project Moonshot's Singapore datasets, generates Singapore bus questions with exact answers, and runs the tests of Singapore's public starter kit for LLM applications on my own RAG app. [Cluster report](https://github.com/LUOaini1213/llm-eval-experiments/blob/main/results/e1/cluster_sensitivity.md).

### [NAVSIM ability ladder](https://github.com/LUOaini1213/navsim-ability-ladder) — what caps planning scores

Planners that see different inputs, scored on the full NAVSIM `navtest` split: 12,146 scenes from 44 driving sessions, one set of scoring data, learned models trained on about 98,000 navtrain scenes, three seeds per input set. The score, PDMS, runs from 0 to 1. Brackets are 95% intervals from resampling whole driving sessions.

- The hand-written kinematic rule scores 0.489. Adding the map centerline gains +0.296 [+0.233, +0.356]; adding ground-truth boxes with a brake gains +0.040 [+0.028, +0.051]. Information and control law change together there, so the ratio is not a causal value of map against objects
- Once a small learned planner has the map, adding the ground-truth boxes of the eight nearest objects lowers its score by 0.041 [0.016, 0.067], while the open-loop loss barely moves (0.290 → 0.295). Two Singapore sessions carry 54% of that penalty
- A learned speed profile on the map centerline beats the hand-written speed law in every seed (+0.028 / +0.033 / +0.032). Letting the model draw the path as well does not reproduce across seeds
- Open-loop error is only a coarse filter: its rank correlation with PDMS is −0.83 over nine map-conditioned runs and −0.64 over the seven competitive ones. The two lowest errors are also the two best scores; the order of the rest flips in places
- The pipeline reproduces the published baselines: ConstantVelocity 0.207 (paper 0.206), official EgoStatusMLP 0.655 / 0.674 / 0.663 (paper 0.664 ± 0.009), Human 0.946 (paper 0.948)

### GPU & systems

[**cuda-fused-layernorm**](https://github.com/LUOaini1213/cuda-fused-layernorm) — a fused residual-add + LayerNorm kernel hand-written in CUDA C++ (NVRTC), ported from Triton and compared on one T4 over 12 shape and dtype cases. The median speedup over eager is 1.341× for Triton and 1.087× for the CUDA port; the port is slower than Triton in all 12 cases (median 0.812×, best 0.997×), and inside a 6-layer Transformer it gives no speedup over eager either (median 0.983×). Both use fixed launch settings, and why Triton wins is still open. Every recorded run passed the kernel a wrong eps, so the fp32 error fails the accuracy gate; the wrapper is fixed, and accuracy and speed still need a GPU rerun.

[**vllm-sm75-throughput**](https://github.com/LUOaini1213/vllm-sm75-throughput) — vLLM serving Qwen2.5-0.5B in fp16 on a GTX 1650 (sm_75, no tensor cores) loses 10.9× throughput between one and two concurrent requests. An fp16 matrix multiply shows the same step: going from one input row to two, the effective weight-read bandwidth drops from 99.5 to 4.3 GiB/s. The same script on a T4, which keeps its tensor cores, gives 106.7 → 88.1 (0.83×). Missing tensor cores are the leading explanation; library and driver versions also differ between the two runs. Reported upstream as [pytorch#195716](https://github.com/pytorch/pytorch/issues/195716) and [vllm#54950](https://github.com/vllm-project/vllm/issues/54950).

[**fp16x3-transformer**](https://github.com/LUOaini1213/fp16x3-transformer) — FP32-class accuracy from FP16 tensor cores with compensated arithmetic. Over three T4 sessions the median speedup is 2.875× against the competition's FP32 reference, which stores the full attention matrix, with 117/117 accuracy checks passing (largest error 9.83e-6, limit 2e-3). Most of it comes from fused attention; the compensated matrix multiply accounts for the step from 2.30× to 2.83× in the September ablation. Measured for inference on a T4 only. [Results, sources and limits](https://github.com/LUOaini1213/fp16x3-transformer#what-the-measurements-support).

### [Counterask](https://github.com/LUOaini1213/counterask-webmcp) — a storefront whose tools ask back · [live](https://luoaini1213.github.io/counterask-webmcp/)

Built for The WebMCP Challenge: a one-page menswear store on 9,901 real products (Amazon Reviews 2023) whose `search_products` tool returns **a question** when many products match and one more answer would narrow them down. Checkout is a form only a person can submit. No server, no model, zero tokens; checked by hand on Chrome 152 with WebMCP enabled. The store parses the whole sentence an agent relays: budget, refusals and stated attributes. On 800 generated sentences, adding the parser raised Hit@10 from 0.793 to 0.999 and cut refusals read as requirements from 100% to 0, but those sentences were written along with the parser. On sentences by language-model writers who had never seen it, the parser as it stood before this test (0.993 on its own 800 sentences) scored 0.783 and took 70% of the refusals for wishes; after three rounds of repair, the same sentences, which the repaired parser had not seen either, give **0.916** and 25%. What it still misreads is listed in the README. The benchmark shopper is simulated from product records. Teammate Cui Zixuan's independent implementation lives on the [`cuizi-rewrite`](https://github.com/LUOaini1213/counterask/tree/cuizi-rewrite) branch of the sibling repo; five of its ideas were folded back in.

### [EDA Copilot](https://github.com/LUOaini1213/eda-copilot) — flow Q&A over OpenROAD/ORFS that asks instead of guessing

Offline question answering over the OpenROAD / ORFS scripts and docs plus the reports of one RTL→GDSII run I executed (nangate45/gcd). Answers are retrieved passages with their source, to the line for scripts, logs and reports and to the section for module docs; there is no model behind them. When a question leaves out what decides the answer (setup or hold, which run), it stops with one of 7 reason codes: 12/12 stop cases stop with the right code, and Hit@5 is 22/23 on 23 retrieval cases. With the guard off all 12 are answered anyway, each with a citation, which is why the guard exists. I wrote all 35 cases and tuned the guard on them; on 20 questions kept out of tuning it gets 14. From the run itself: setup timing is not closed (TNS −7.18 ns, WNS −0.16 ns), with timing buffers at 18.7% of standard-cell area.

### [RepostGuard](https://github.com/LUOaini1213/tiktok-techjam-2026-track5) — AI-image detection scored on the repost, not the original

What circulates is rarely the original, so the evaluation runs on images after compression, thumbnails, blur, noise and crops. A CPU-only detector: frozen CLIP and DINOv2-small features plus hand-written forensic statistics, a calibrated linear head and a three-way decision (likely AI, needs review, low signal). On the latest sealed test (384 originals under 19 conditions) the mean AUC is **0.904**: 0.989 on fresh images from the SID-Set dataset and 0.820 on StyleGAN-XL, a generator it had never seen. The shipped policy flags none of 192 real originals. Counting all 19 versions of each image, it sends 87.2% to review and flags 15.0% of the AI ones by itself (29.2% on SID-Set, 0.8% on StyleGAN-XL). **Built against the TechJam Track 5 brief and never submitted — not a competition entry.**

### [CE5212 — LLM as approver](https://github.com/LUOaini1213/ce5212-llm-coordinator)

Rules propose, the model only says yes or no. In the logged run 137 of 180 checks (76%) had no action to approve and never reached the model; it approved the other 43, all passenger-information broadcasts. So the run shows that the model is usually not needed, not how well it judges. Runs with the model, with rules only and without coordination give identical trips for all 645 commuters

### TechJam 2026 — four entries, none placed

- [Track 1 · Glass Box](https://github.com/LUOaini1213/track1): every agent run is drawn as a timeline, the configured key and key-shaped strings are masked before records are stored, and finished traces go to an OTLP collector through a durable outbox. Built on the official starter. Against a local test receiver, delivery resumes after HTTP 503, a timeout and a killed process; the outbox raises the p95 cost of persisting 100 spans from 2.1 to 12.1 ms. Single-user proof of concept. [Recovery and overhead record](https://github.com/LUOaini1213/track1/blob/main/docs/OTLP_DELIVERY.md)
- [Track 2 · RecAgent](https://github.com/LUOaini1213/recagent-techjam2026-track2): Claude proposes each hypothesis, writes the code and reads the official evaluator's scores over 23 iterations. Test 0.6015 against the organisers' FM baseline at 0.5946
- [Track 3 · fp16x3](https://github.com/LUOaini1213/fp16x3-transformer): see GPU & systems above
- [Track 4 · ByteSize](https://github.com/LUOaini1213/track4): three hand-set rules decide whether the shopping agent asks or recommends. On 800 simulated sessions they turn 612 rank-1 recommendations into 672 with no loss in hit rate, for slightly longer dialogues (2.71 → 2.90 turns). No LLM calls

## Data and logistics

### [malaysia-auto-ask](https://github.com/LUOaini1213/malaysia-auto-ask)

1,436,804 official car registrations through Python checks and a single-node HDFS / Hive / YARN run into 1,536 aggregates, served read-only from MySQL. Hive and an independent Python pass agree on all of them, and the copy in MySQL matches. The older ask-the-data demo runs on synthetic numbers and stops when a question is ambiguous (22 of 30 answered, 8 stopped)

### [LP / MIP from scratch](https://github.com/LUOaini1213/lp-mip-from-scratch) — how much the formulation matters

A modelling layer, two-phase tableau simplex, branch and bound and Gomory fractional cuts on NumPy, every answer cross-checked against HiGHS. The same fleet problem written two ways: choosing which trip follows which closes in **one node**; assigning trips to numbered vehicles needs **21–31 nodes** for the same answer, whatever the branching rule, search order or cuts, because its bound drops from 3.0 to 1.0. In a second problem, production planning, tightening big-M from 10,000 to each product's own capacity moves the bound from 1,086.54 to 970.51 and the tree from 19 nodes to 5. Dantzig pricing cycles on Beale's example (stopped at 203 iterations) where Bland finishes in 9. Cuts close 3 of 4 knapsacks at the root and grow the fourth tree from 29 to 31 nodes; over the 5,376 integer points of three of the knapsacks, no feasible one is cut off. Toy sizes, and 43.5× slower than HiGHS on a dense 80×120 LP. Written in September 2026 as a personal project; column generation is not implemented.

---

## Stack

**AI / product:** agent workflows · LLM evaluation · HITL · tool calling · guardrails · PRD / acceptance
**Engineering:** Python · PyTorch · CUDA C++ (NVRTC) · Triton · vLLM · FastAPI · TypeScript · Rust · SUMO · OpenROAD/ORFS · WebMCP · SQL
**Domain:** transport engineering · construction workflows · tendering
