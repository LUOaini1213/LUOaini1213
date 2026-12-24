# All projects by field

100 public repositories, grouped the same way as the [front page](README.md). Each line says what the project does, what came out and, where it matters, the main limit.

[Transport and civil engineering](#transport) (49) · [AI and product](#ai) (25) · [Data and logistics](#data) (26)

<a name="transport"></a>

## Transport and civil engineering · 交通与土木

### Buses, roads and parking

- **[Bus network monitor](https://github.com/LUOaini1213/sg-bus-network-monitor)** ([live](https://luoaini1213.github.io/sg-bus-network-monitor/)): Shared corridors, stop demand and arrival accuracy for Singapore's buses, collected on weekday mornings. Predicted arrivals are off by 42 s on average when a bus is due within 2 minutes, and by 104 s when it is 10 to 20 minutes away. Actual arrivals are inferred from the same feed.
- **[Bus priority on one arterial](https://github.com/LUOaini1213/sg-bus-priority-sumo)**: Longer bus lanes, signal priority and queue jumps in simulation: none made buses measurably faster over 20 random runs. Synthetic demand.
- **[Four-stage transport model](https://github.com/LUOaini1213/sg-strategic-transport-model)**: In the model, a new rail line lifts public-transport share in the west of Singapore by 0.30 points, or 0.17 to 1.51 depending on one uncertain setting. Road flows are not checked against counts.
- **[Traffic impact screening](https://github.com/LUOaini1213/sg-tia-screening)**: Three junctions near a housing site stay at or under 0.89 of capacity once signals are re-optimised. Background traffic is synthetic.
- **[Night road works in stages](https://github.com/LUOaini1213/sg-road-works-staging)**: Lane-closure plans for an invented scheme and their simulated traffic effect: at most 1.4 s more per car, if night demand is 30% of the morning peak.
- **[Traffic signal controller](https://github.com/LUOaini1213/traffic-signal-controller)**: Written in C++20 with a separate safety layer. In simulation, 16% less delay than a fixed plan at low demand, 30% more at saturation.
- **[Ramp-metering test bench](https://github.com/LUOaini1213/sim-eval-agent)**: Runs controllers in SUMO, traces each failure to its cause and re-checks the limits over 20 random runs.
- **[Expressway weaving section](https://github.com/LUOaini1213/ce5203-aye-weaving)**: Course project: video counts, simulation and ramp metering. With entry delay counted, ramp metering does worse than nothing in 11 of 12 runs.
- **[Campus shuttle routing](https://github.com/LUOaini1213/campus-bus-routing)**: Time-dependent shortest paths; four solvers agree on 600 of 600 queries. Synthetic network.
- **[Bus fleet audit](https://github.com/LUOaini1213/sg-bus-fleet-audit)**: Asset and maintenance records of a synthetic 607-bus fleet: 77 of 85 planted errors found, with 59 false alarms.
- **[Autonomous shuttle routes](https://github.com/LUOaini1213/sg-av-route-readiness)** ([live](https://luoaini1213.github.io/sg-av-route-readiness/)): Desk assessment of three announced routes, down to a 459-row risk register. Public data only.
- **[Car-sharing viability](https://github.com/LUOaini1213/sg-car-sharing-viability)**: A new round-trip shared car needs about 11.7 rented hours a day to break even. Operating costs are assumed.
- **[Car-park feed health](https://github.com/LUOaini1213/sg-hdb-carpark-ops)**: 322 of 2,007 public car parks failed a data-health rule in four weeks; some may simply have been full.
- **[Bus ridership in Power BI](https://github.com/LUOaini1213/sg-transport-powerbi)**: Ridership, corridor speeds and walking coverage, with every measure recomputed in Python.

### Rail and tunnels

- **[Metro alignment from open maps](https://github.com/LUOaini1213/sg-rail-alignment-check)**: A 10 km line rebuilt from OpenStreetMap; 4 of 7 main curves fit a radius of 342 to 349 m. Transition lengths cannot be recovered.
- **[Tunnel settlement screening](https://github.com/LUOaini1213/sg-tunnel-settlement-assessment)**: 13 invented buildings above a synthetic twin tunnel; 7 need a closer look. A student study, not a design.
- **[Land along a rail corridor](https://github.com/LUOaini1213/sg-rail-corridor-land-screening)**: A fictional link touches 33 to 43 land lots per variant, and the ranking depends on how buildings are counted.
- **[Rail delay claim audit](https://github.com/LUOaini1213/sg-rail-delay-claims-audit)**: A synthetic claim rechecked from raw logs: 27 of 33 planted errors found, and the payment falls by 13%.
- **[Station compliance register](https://github.com/LUOaini1213/sg-rail-station-compliance-register)**: 58 legal and code obligations of a generic station turned into 381 dated tasks; 16 entries are still unverified.
- **[Rail operator contracts](https://github.com/LUOaini1213/sg-rail-commercial-arrangements)**: Who carries the risk in four contract types: the chance of a loss is 24% under net cost and 3% under a service fee. Placeholder terms.
- **[Metro compressor maintenance](https://github.com/LUOaini1213/metro-pt-predictive-maintenance)**: Sensor alarms for one Porto metro train's air compressor: the most sensitive of four detectors raises an alarm before or during all four leaks, at 5.9 false alarms a week, but early warning is not shown to beat chance.

### BIM, bridges and façades

- **[Curved bridge BIM](https://github.com/LUOaini1213/bridge-bim)**: From road alignment to IFC 4.3: 1,470 elements, a 4D erection schedule and 32 checks, each proven to fail on a broken model.
- **[Curtain wall BIM](https://github.com/LUOaini1213/facade-bim)**: 810 panels on a fictional office block with data, design checks, an install schedule and a reproducible IFC4 export.
- **[IFC pre-check for Singapore submissions](https://github.com/LUOaini1213/ifcsg-precheck)** ([live](https://luoaini1213.github.io/ifcsg-precheck/)): Checks a model against the IFC+SG mapping before a CORENET X submission and fills what the model already implies.
- **[Façade shop drawings](https://github.com/LUOaini1213/facade-shop-drawings)**: Shop drawings, member lists and bar-cutting plans for the 810-panel façade model: 2,027 bars at a 76.7% yield. Not for construction.
- **[3D town model from open data](https://github.com/LUOaini1213/sg-3d-city-lod1)**: 3,683 buildings of one Singapore town; 82.1% of the heights are an assumed 6 m.
- **[Façade mock-up frame solver](https://github.com/LUOaini1213/facade-vmu-revit)**: Geometry, loads and a frame solver for a fictional mock-up. Unfinished: the solver has not been run on the mock-up and there is no Revit model.

### Planning, roads and buildings

- **[Jurong East area study](https://github.com/LUOaini1213/sg-local-area-planning-study)**: 24% of residents live within 800 m of a metro exit, and 80% will once two new lines open.
- **[Street greenery and density](https://github.com/LUOaini1213/sg-streetscape-density)** ([live](https://luoaini1213.github.io/sg-streetscape-density/)): Greenery measured from street photos against planned density: density explains almost none of it.
- **[Highway design calculations](https://github.com/LUOaini1213/highway-design-calcs)**: Geometry, earthwork and pavement for a 3 km road; 28 of 29 alignment checks pass and the miss is reported. Invented terrain.
- **[Pavement maintenance planning](https://github.com/LUOaini1213/pavement-maintenance-ai)**: Condition forecasts and yearly budgets on US road data; machine learning beats simple baselines only for cracking.
- **[Utility tunnel cost-benefit](https://github.com/LUOaini1213/sg-utility-tunnel-cba)**: Against buried services: a net cost of S$31.8 million per km over 100 years, and the sign depends on assumed costs.
- **[Construction productivity](https://github.com/LUOaini1213/sg-construction-productivity)**: Value added per hour grew 1.05% a year from 2009 to 2025, against 2.82% across the economy.
- **[Data-centre build plan](https://github.com/LUOaini1213/datacenter-build-pm)**: Feasibility, design review and schedule for a hypothetical 20 MW site. Tariffs are assumed and site records synthetic.

### Water, energy and environment

- **[Coastal flood map](https://github.com/LUOaini1213/sg-coastal-inundation)** ([live](https://luoaini1213.github.io/sg-coastal-inundation/)): A 100-year event floods 7.9 km² of Singapore today and 13.7 km² by 2100 in the highest scenario, if there were no defences.
- **[Storm drain design](https://github.com/LUOaini1213/sg-drainage-swmm)**: The rational method checked in a storm-water model: peaks come out 1.25 to 1.36 times higher with 5-minute rain. Synthetic catchment.
- **[Sewer network for a new town](https://github.com/LUOaini1213/sg-sewerage-planning)**: 21.8 km of gravity sewer, sized and costed at S$164 million. The layout is synthetic.
- **[Water loss and leak detection](https://github.com/LUOaini1213/water-leak-detection)**: On a public benchmark, detection is only modestly better than raising blind alarms.
- **[Rooftop solar on bus depots and interchanges](https://github.com/LUOaini1213/sg-rooftop-solar-assessment)**: Desk estimate for eight roofs: 8.3 MWp and 11.5 GWh a year. The usable roof share is assumed.
- **[Air-quality data checks](https://github.com/LUOaini1213/sg-env-monitoring-qa)**: 997 live PM2.5 readings were later revised by 10 µg/m³ or more, and no detector reliably beat simple rules.

### Vehicle safety and driver assistance

- **[Emergency braking on a CAN bus](https://github.com/LUOaini1213/can-bus-analyzer)**: 41 generated fault cases on a virtual bus: 38 pass and 3 fail. Toy vehicle model.
- **[Emergency-braking regulation tests](https://github.com/LUOaini1213/r152-aeb-scenario-tests)**: The same braking function in UN R152 scenarios: it meets the impact-speed limits, but not the 5 m/s² demand at every point.
- **[Highway assist tests](https://github.com/LUOaini1213/r171-dcas-highway-assist)**: A self-written highway assist against 55 requirements over 775 simulated cases.
- **[Driver distraction warnings](https://github.com/LUOaini1213/dms-distraction-warning-tests)**: 56 testable requirements drawn from regulation; 86 of 96 protocol cases pass and 10 do not apply. Synthetic gaze data.
- **[Driver assistance for six markets](https://github.com/LUOaini1213/adas-localization-feasibility)**: What must change for each export market: an 88-row clause matrix and a sensor feasibility calculator.
- **[Over-the-air update campaigns](https://github.com/LUOaini1213/ota-r156-campaign-planner)**: Staged rollouts with injected faults; the vehicle client rejects all 14 attacks and survives 249 power cuts in tests.
- **[Automated-driving crash reports](https://github.com/LUOaini1213/nhtsa-sgo-odd-analysis)**: Where and when reported US crashes happen. Descriptive only, because the data has no exposure.
- **[Smart features for Malaysia](https://github.com/LUOaini1213/malaysia-smart-feature-benchmark)**: 7 car models by 23 features, with 110 of 161 cells backed by a source.
- **[Air-taxi collision avoidance](https://github.com/LUOaini1213/evtol-daa-sim)**: Over 6,000 synthetic encounters, avoidance cuts loss of separation from 21.2% to 0.3% at best.

<a name="ai"></a>

## AI and product · AI 与产品

### Assistants and agents

- **[Civil Buddy](https://github.com/LUOaini1213/civil-buddy)**: AI workbench for civil, construction and tender work. Code computes where each crate goes and how many containers are needed; a person confirms high-risk work.
- **[Civil Buddy for façade contractors](https://github.com/LUOaini1213/civil-buddy-sme)**: Links a tender's logistics clauses to the packing plan and hands what the plan cannot answer to a person. Team entry, 3rd in the SME category of the NUS-ISS Show Me Your Agents Hackathon 2026.
- **[Counterask](https://github.com/LUOaini1213/counterask-webmcp)** ([live](https://luoaini1213.github.io/counterask-webmcp/)): A shop whose search tool asks back when the answer would be a guess. On test sentences written by language models that had never seen it, the right product is in the top ten 92% of the time, up from 78% before the last repairs.
- **[Glass Box](https://github.com/LUOaini1213/track1)**: Every agent run as a timeline, with known secret patterns masked and trace delivery that resumes after a crash. Proof of concept.
- **[Workplace assistant](https://github.com/LUOaini1213/workplace-ai-assistant)**: Cited answers, digests and tool calls a person confirms, over a public mailing list. The best local model passes 61 of 74 tasks.
- **[Ask the bus map](https://github.com/LUOaini1213/sg-transit-geo-assistant)**: Plain-English questions become checked, read-only SQL and a map layer. Best local model: 22 of 26 test questions.
- **[Ask the zoning plan](https://github.com/LUOaini1213/sg-masterplan-assistant)**: Zoning questions become a query, a table and a map; 14 of 20 right on a blind first run. Two planning areas.
- **[Building-code search](https://github.com/LUOaini1213/fm-knowledge-assistant)**: Finds the right clause first for 36 of 40 questions. Its answer check withheld every generated answer, so it works as a search tool.
- **[EDA Copilot](https://github.com/LUOaini1213/eda-copilot)**: Answers chip-design flow questions with the source passage, or stops and says why; 14 of 20 on questions kept out of tuning. No language model.
- **[ByteSize](https://github.com/LUOaini1213/track4)**: A shopping agent that decides when it has asked enough: 60 more first-place hits over 800 simulated sessions than without its extra questions, for slightly longer dialogues. No LLM calls.
- **[LLM as approver](https://github.com/LUOaini1213/ce5212-llm-coordinator)**: Course project: rules propose, the model only approves. 76% of 180 control steps never needed it.

### Model evaluation and performance

- **[LLM judge experiments](https://github.com/LUOaini1213/llm-eval-experiments)**: Five small judges and their juries on 400 answers with known truth. The best single judge, given a reference answer, scores highest, at 93.2%.
- **[NAVSIM ability ladder](https://github.com/LUOaini1213/navsim-ability-ladder)**: What a driving planner gains from a map, object boxes and a learned speed, on 12,146 scenes.
- **[fp16x3 Transformer](https://github.com/LUOaini1213/fp16x3-transformer)**: FP32-class accuracy from FP16 tensor cores: 2.875× median speedup over the reference on a T4, most of it from fused attention.
- **[vLLM on cards without tensor cores](https://github.com/LUOaini1213/vllm-sm75-throughput)**: In fp16 on a GTX 1650, throughput falls 10.9× between one and two requests. Missing tensor cores are the likely cause, not a proven one.
- **[Fused LayerNorm in CUDA](https://github.com/LUOaini1213/cuda-fused-layernorm)**: A hand-written kernel against Triton on the same card: slower in all 12 cases.
- **[RecAgent](https://github.com/LUOaini1213/recagent-techjam2026-track2)**: A model proposes, codes and scores ranking experiments: 0.6015 on test against a 0.5946 baseline.

### Vision

- **[Driving scene in 3D](https://github.com/LUOaini1213/driving-3dgs)** ([live](https://luoaini1213.github.io/driving-3dgs/)): Eight seconds of road video rebuilt as a scene you can move through in the browser.
- **[Traffic camera analytics](https://github.com/LUOaini1213/sg-traffic-camera-analytics)**: Fine-tuning lifts mAP50 from 0.413 to 0.539 on cameras the detector never saw, but a second training run reached only 0.477. The test set is 65 frames.
- **[RepostGuard](https://github.com/LUOaini1213/tiktok-techjam-2026-track5)**: Spots AI-generated images after compression, crops and noise: AUC 0.904 on the latest sealed test, 0.820 on an unseen generator. It sends 87% of views to a person.

### Product, service design and security

- **[E-service usability review](https://github.com/LUOaini1213/hsa-eservice-ux-review)** ([live](https://luoaini1213.github.io/hsa-eservice-ux-review/)): 26 issues in two public medical-device services, and a prototype of the worst-rated flow that halves modelled task time for one type of user. Not yet tested with users.
- **[E-service product backlog](https://github.com/LUOaini1213/hsa-eservice-agile-backlog)** ([live](https://luoaini1213.github.io/hsa-eservice-agile-backlog/)): 34 user stories, 53 acceptance scenarios and a release plan for a proposed web page that shows which licences and fees apply to a medical device; 31 of the scenarios run automatically against a prototype. Assumed team, no real sprint.
- **[App review analysis](https://github.com/LUOaini1213/keeta-review-voc)** ([live](https://luoaini1213.github.io/keeta-review-voc/)): 2,572 public reviews from 7 markets, at most the latest 500 each. Customer service leads the complaints in 5 of the 6 markets with enough data.
- **[Security review of four repositories](https://github.com/LUOaini1213/oss-security-review)**: Six scanners over my own projects, every hit read, fixes pushed to three.
- **[AI engineering questions in Chinese](https://github.com/LUOaini1213/ai-engineering-interview-questions-company-wise-zh)**: Chinese translation of a public question list (Apache-2.0).

<a name="data"></a>

## Data and logistics · 数据与物流

### Logistics and trade

- **[Logistics stress monitor](https://github.com/LUOaini1213/sg-logistics-resilience-monitor)** ([live](https://luoaini1213.github.io/sg-logistics-resilience-monitor/)): 17 early signals from public data for Singapore's logistics sector, back-tested on 8 disruptions: 0.79 false alarms per signal per year in the 2023 to 2026 test period. Data to October 2026, not a live feed.
- **[Delivery routing](https://github.com/LUOaini1213/delivery-vrptw)**: A search heuristic on the 56 Solomon benchmark problems, checked against an exact solver on small cuts of them, then simulated drone delivery days.
- **[Warehouse and stock policy](https://github.com/LUOaini1213/global-logistics-ops)**: Slotting saves 23% of walking on real orders against random placement, not the 49% seen on synthetic ones; plus stock policy, landed cost and returns.
- **[Warehouse network for faster delivery](https://github.com/LUOaini1213/ecommerce-warehouse-network)** ([live](https://luoaini1213.github.io/ecommerce-warehouse-network/)): On 99,441 real orders from an online marketplace in Brazil, handing parcels over by the next working day would cut average delivery from 10.0 to 8.8 days at the same freight. A small rented warehouse in Rio comes next, if a day saved is worth 6.6 reais. Warehouse fees are assumed.
- **[Berth and crane planning](https://github.com/LUOaini1213/port-berth-crane-scheduling)**: 21 of 25 generated cases solved to proven optimum, 14 to 48% cheaper than first come, first served.
- **[Shipping schedule assistant](https://github.com/LUOaini1213/shipping-schedule-assistant)**: Answers with a citation or refuses; 10 of 18 unseen answerable questions exactly right. Invented schedule.
- **[Cross-border quotation kit](https://github.com/LUOaini1213/cross-border-solution-kit)**: A shipment request becomes costed route options and a quotation. Freight rates are illustrative.
- **[Customs onboarding checks](https://github.com/LUOaini1213/brokerage-onboard-assist)**: The readiness check flags 82.6% of shipment holds, an upper bound because the data is synthetic.
- **[Waste collection planning](https://github.com/LUOaini1213/sg-waste-collection-ai)** ([live](https://luoaini1213.github.io/sg-waste-collection-ai/)): Routing, bin forecasting and simulation; forecast error 7.0 points against 8.4 for the best simple baseline.
- **[New-product allocation](https://github.com/LUOaini1213/new-product-allocation)**: Splitting first stock by marginal value gains 0.95% on public retail data; the forecast does not clearly beat a median.

### Factories and batteries

- **[Replanning after a machine stops](https://github.com/LUOaini1213/manufacturing-planning-agent)** ([live](https://luoaini1213.github.io/manufacturing-planning-agent/)): Compare plans from one snapshot, keep finished work, confirm, continue. Small synthetic example, no language model.
- **[Fab capacity, four ways](https://github.com/LUOaini1213/fab-capacity-planner)**: People, not machines, limit a simulated five-machine teaching fab: 60.9 lots started a week, against 88.2 if staff were unlimited.
- **[Fab process control](https://github.com/LUOaini1213/fab-process-control)**: On real sensor data, unsupervised alarms rank failures no better than chance. Control and experiments run on a simulator.
- **[Cleanroom and chiller plant](https://github.com/LUOaini1213/fab-facilities-hvac)**: Cooling calculations, and fault detection on a simulated chiller plant; false alarms jump when the test months come from another season.
- **[Tool hookup planner](https://github.com/LUOaini1213/tool-hookup-planner)**: 52 utility connections routed in 3D through a synthetic sub-fab without a clash, then costed and scheduled.
- **[Lot tracing and defects](https://github.com/LUOaini1213/mini-mes-quality)**: Both planted causes found in 80% of 20 random runs. Real circuit-board images, synthetic factory records.
- **[Battery life prediction](https://github.com/LUOaini1213/battery-early-warning)**: From early cycles of 124 public cells: an error of 92 cycles, against 91 in the paper.
- **[Battery alerts in real time](https://github.com/LUOaini1213/battery-stream-alerts)**: Kafka, Flink and ClickHouse; the alerts are identical after a forced crash. Four lab cells replayed.

### Data platforms and analysis

- **[Car registration warehouse](https://github.com/LUOaini1213/malaysia-auto-ask)**: 1.44 million official records, counted with Hive. A separate Python pass checks the counts, and MySQL serves them through fixed SQL.
- **[Traffic data lakehouse](https://github.com/LUOaini1213/sg-traffic-lakehouse)**: 3.6 million rows with no duplicate key after three forced crashes; two engines give the same tables.
- **[Transit open-data API](https://github.com/LUOaini1213/sg-transit-cloud-api)**: Serverless and deployed by Terraform, to a local cloud emulator rather than a real account.
- **[Early warning for course dropouts](https://github.com/LUOaini1213/learning-analytics-oulad)**: 10.7 million learning-platform clicks replayed week by week; in one test intake, 78% of the students flagged first at day 28 were truly at risk, against 41% overall. UK distance learning.
- **[Jobs and skills](https://github.com/LUOaini1213/sg-jobs-skills-insights)**: 1,977 Singapore job roles linked to occupations, vacancies and wages. A text matcher ranks the official occupation code first for 45% of the 1,248 roles that have one.
- **[Visitor arrivals forecast](https://github.com/LUOaini1213/sg-visitor-arrivals-forecast)**: Machine learning ties simple baselines 1 to 12 months ahead, and its 80% intervals held only 72.5% of the time after reopening.
- **[Stress from a wrist sensor](https://github.com/LUOaini1213/wearable-stress-hrv)**: On 15 people in a public dataset, wrist heart rate is 1.6 bpm off a chest ECG on average but usable in only 19% of stress-task windows. Stress detection scores F1 0.87 to 0.94; a rule that only reads the clock gets 0.98, because the calm part always came first.
- **[LP and MIP from scratch](https://github.com/LUOaini1213/lp-mip-from-scratch)**: My own solver, checked against HiGHS on every instance. The same fleet problem takes 1 search node written one way and 21 to 31 the other.
