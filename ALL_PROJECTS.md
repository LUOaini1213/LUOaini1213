# All projects by field

130 public repositories, grouped the same way as the [front page](README.md). Each line says what the project does, what came out and, where it matters, the main limit.

[Transport and civil engineering](#transport) (56) · [AI and product](#ai) (37) · [Data and logistics](#data) (35)

<a name="transport"></a>

## Transport and civil engineering · 交通与土木

### Buses, roads and parking

- **[Bus network monitor](https://github.com/LUOaini1213/sg-bus-network-monitor)** ([live](https://luoaini1213.github.io/sg-bus-network-monitor/)): Shared corridors and stop demand for Singapore's buses from open data, and how good the arrival predictions are at 41 stops on three main roads: off by 42 s on average when a bus is due within 2 minutes, and by 104 s when it is 10 to 20 minutes away. Actual arrivals are inferred from the same feed.
- **[Bus priority on one arterial](https://github.com/LUOaini1213/sg-bus-priority-sumo)**: Longer bus lanes, signal priority and queue jumps in simulation: none made buses measurably faster over 20 random runs. Synthetic demand.
- **[Four-stage transport model](https://github.com/LUOaini1213/sg-strategic-transport-model)**: In the model, a new rail line lifts public-transport share in the west of Singapore by 0.30 points, or 0.17 to 1.51 depending on one uncertain setting. Road flows are not checked against counts.
- **[Traffic impact screening](https://github.com/LUOaini1213/sg-tia-screening)**: Three junctions near a housing site stay at or under 0.89 of capacity once signals are re-optimised. Background traffic is synthetic.
- **[Night road works in stages](https://github.com/LUOaini1213/sg-road-works-staging)**: Lane-closure plans for an invented scheme and their simulated traffic effect: at most 1.4 s more per car, if night demand is 30% of the morning peak.
- **[Traffic signal controller](https://github.com/LUOaini1213/traffic-signal-controller)**: Written in C++20 with a separate safety layer. In simulation, 16% less delay than a fixed plan at low demand, 30% more at saturation.
- **[Junction signal check-up](https://github.com/LUOaini1213/junction-signal-checkup)** ([live](https://luoaini1213.github.io/junction-signal-checkup/)): How many tracked cars must a map app see before it may say a direction has too little or spare green time? Set on Los Angeles data and tested once on Atlanta: it said "green to spare" 501 times and was wrong 9 times, and gave no advice 97% of the time. No direction in the test truly lacked green, so that message is untested.
- **[Ramp-metering test bench](https://github.com/LUOaini1213/sim-eval-agent)**: Tests controllers for the traffic lights on motorway on-ramps in the SUMO traffic simulator: changes one condition at a time to see what makes them fail, then re-checks the limits over 20 random runs. Synthetic road and demand.
- **[Expressway weaving section](https://github.com/LUOaini1213/ce5203-aye-weaving)**: Group course project: video counts, simulation and ramp metering (traffic lights on the on-ramp). With entry delay counted, ramp metering does worse than nothing in 11 of 12 runs.
- **[Campus shuttle routing](https://github.com/LUOaini1213/campus-bus-routing)**: Time-dependent shortest paths; four solvers agree on 600 of 600 queries. Synthetic network.
- **[Bus fleet audit](https://github.com/LUOaini1213/sg-bus-fleet-audit)**: Asset and maintenance records of a synthetic 607-bus fleet: 77 of 85 planted errors found, with 59 false alarms.
- **[Autonomous shuttle routes](https://github.com/LUOaini1213/sg-av-route-readiness)** ([live](https://luoaini1213.github.io/sg-av-route-readiness/)): Desk assessment of three announced routes, down to a 459-row risk register. Public data only.
- **[Robotaxi help desk](https://github.com/LUOaini1213/robotaxi-service-ops)** ([live](https://luoaini1213.github.io/robotaxi-service-ops/)): Public California reports show where riders and cars get stuck; a prototype then ranks calls for help. On 126 made-up calls, keyword rules missed 12 of 66 urgent ones, and rules plus a small local model missed 1. No real rider has used it.
- **[Car-sharing viability](https://github.com/LUOaini1213/sg-car-sharing-viability)**: A new round-trip shared car needs about 11.7 rented hours a day to break even. Operating costs are assumed.
- **[Car-park feed health](https://github.com/LUOaini1213/sg-hdb-carpark-ops)**: 322 of 2,007 public car parks failed a data-health rule in four weeks; some may simply have been full.
- **[Bus ridership in Power BI](https://github.com/LUOaini1213/sg-transport-powerbi)**: Ridership, corridor speeds and walking coverage, with every measure recomputed in Python.

### Rail and tunnels

- **[Metro alignment from open maps](https://github.com/LUOaini1213/sg-rail-alignment-check)**: A 10 km stretch of Singapore's East West Line rebuilt from OpenStreetMap; 4 of 7 main curves fit a radius of 342 to 349 m. How long the easing between straight and curve is cannot be recovered.
- **[Tunnel settlement screening](https://github.com/LUOaini1213/sg-tunnel-settlement-assessment)**: 13 invented buildings above a synthetic twin tunnel; 7 need a closer look. A student study, not a design.
- **[Land along a rail corridor](https://github.com/LUOaini1213/sg-rail-corridor-land-screening)**: A fictional link touches 33 to 43 land lots per variant, and the ranking depends on how buildings are counted.
- **[Rail delay claim audit](https://github.com/LUOaini1213/sg-rail-delay-claims-audit)**: A synthetic claim rechecked from raw logs: 27 of 33 planted errors found, and the payment falls by 13%.
- **[Station compliance register](https://github.com/LUOaini1213/sg-rail-station-compliance-register)**: 58 legal and code obligations of a generic station, and a 2027 calendar of 381 tasks for an invented list of equipment, most of them monthly lift and escalator checks. 16 entries are still unverified.
- **[Rail operator contracts](https://github.com/LUOaini1213/sg-rail-commercial-arrangements)**: Who carries the risk in four contract types: the operator's chance of a loss is 24% if it keeps the fares and 3% if it is paid a fee. Without the assumed pandemic both are about 3%. Placeholder terms.
- **[Metro compressor maintenance](https://github.com/LUOaini1213/metro-pt-predictive-maintenance)**: Sensor alarms for one Porto metro train's air compressor: the most sensitive of four detectors raises an alarm before or during all four leaks, at 5.9 false alarms a week, but early warning is not shown to beat chance.
- **[Turnout fault reader](https://github.com/LUOaini1213/turnout-fault-reader)** ([live](https://luoaini1213.github.io/turnout-fault-reader/?lang=en)): Reads US railway accident reports and says whether the turnout itself failed, which part, and which rule applies. On 9,451 unread reports it finds 39.4% of the turnout faults and six keywords find 34.6%, with fewer false alarms. The line set beforehand was 10 points better, so it missed.

### BIM, bridges and façades

- **[Curved bridge BIM](https://github.com/LUOaini1213/bridge-bim)**: A fictional highway bridge from road alignment to IFC 4.3: 1,470 elements, a 4D erection schedule and 32 checks, each proven to fail on a broken model.
- **[Curtain wall BIM](https://github.com/LUOaini1213/facade-bim)**: 810 panels on a fictional office block with data, design checks, an install schedule and a reproducible IFC4 export.
- **[IFC pre-check for Singapore submissions](https://github.com/LUOaini1213/ifcsg-precheck)** ([example report](https://luoaini1213.github.io/ifcsg-precheck/)): Checks that a building model carries the data that Singapore's approval portal, CORENET X, asks for, and fills in what the model already implies. Not a code-compliance check; the example uses made-up rules.
- **[Façade shop drawings](https://github.com/LUOaini1213/facade-shop-drawings)**: Shop drawings, member lists and bar-cutting plans for the 810-panel façade model: 2,027 bars at a 76.7% yield. Not for construction.
- **[3D town model from open data](https://github.com/LUOaini1213/sg-3d-city-lod1)**: 3,683 buildings of one Singapore town; 82.1% of the heights are an assumed 6 m.
- **[Façade mock-up frame solver](https://github.com/LUOaini1213/facade-vmu-revit)**: Geometry, loads and a frame solver for a fictional mock-up. Unfinished: the solver has not been run on the mock-up and there is no Revit model.

### Planning, roads and buildings

- **[Jurong East area study](https://github.com/LUOaini1213/sg-local-area-planning-study)**: 24% of residents live within 800 m of a metro exit, and 80% will once two new lines open.
- **[Public requests about roads](https://github.com/LUOaini1213/city-feedback-time-limits)**: 264,573 requests to New York's transport department. "Closed" may not mean "fixed": 29% of street light cases closed on exactly day 10. A forecast four weeks ahead was off by 26%, against 29% for the best simple method.
- **[Place data quality](https://github.com/LUOaini1213/place-data-quality)** ([live](https://luoaini1213.github.io/place-data-quality/)): Compares OpenStreetMap with government data in Singapore and lists 806 mismatches to review. Fixing the first 100 covers 53.7% of the estimated impact, against 12.8% in random order. In a sample of 130, 83 held up.
- **[Street greenery and density](https://github.com/LUOaini1213/sg-streetscape-density)** ([live](https://luoaini1213.github.io/sg-streetscape-density/)): Greenery measured from street photos against planned density: density explains almost none of it.
- **[Highway design calculations](https://github.com/LUOaini1213/highway-design-calcs)**: Geometry, earthwork and pavement for a 3 km road; 28 of 29 alignment checks pass and the miss is reported. Invented terrain.
- **[Pavement maintenance planning](https://github.com/LUOaini1213/pavement-maintenance-ai)**: Condition forecasts and yearly budgets on North American road data; machine learning beats simple baselines only for cracking.
- **[Utility tunnel cost-benefit](https://github.com/LUOaini1213/sg-utility-tunnel-cba)**: Against buried services: a net cost of S$31.8 million per km over 100 years, and the sign depends on assumed costs.
- **[Construction productivity](https://github.com/LUOaini1213/sg-construction-productivity)**: In Singapore, value added per hour in construction grew 1.05% a year from 2009 to 2025, against 2.82% across the whole economy.
- **[Data-centre build plan](https://github.com/LUOaini1213/datacenter-build-pm)**: Feasibility, design review and schedule for a hypothetical 20 MW site. Tariffs are assumed and site records synthetic.

### Water, energy and environment

- **[Coastal flood map](https://github.com/LUOaini1213/sg-coastal-inundation)** ([live](https://luoaini1213.github.io/sg-coastal-inundation/)): A 100-year event would cover 7.9 km² of Singapore today and 13.7 km² by 2100 in the highest scenario, if there were no defences. Rough screening, not checked against real floods.
- **[Storm drain design](https://github.com/LUOaini1213/sg-drainage-swmm)**: The rational method checked in a storm-water model: peaks come out 25 to 36% higher when rain is entered in 5-minute steps. Synthetic catchment.
- **[Sewer network for a new town](https://github.com/LUOaini1213/sg-sewerage-planning)**: 21.8 km of gravity sewer, sized and costed at S$164 million. The layout is synthetic and most unit costs are assumed.
- **[Water loss and leak detection](https://github.com/LUOaini1213/water-leak-detection)**: On a simulated public benchmark, detection is only modestly better than raising blind alarms.
- **[Rooftop solar on bus depots and interchanges](https://github.com/LUOaini1213/sg-rooftop-solar-assessment)**: Desk estimate for eight roofs: 8.3 MWp and 11.5 GWh a year. The usable roof share is assumed.
- **[Campus energy watch](https://github.com/LUOaini1213/campus-energy-watch)** ([live](https://luoaini1213.github.io/campus-energy-watch/)): Two years of real public meter readings from 76 campus buildings, turned into energy measures and daily alerts with SQL. On electricity, a simple rule finds 55.0% of planted faults and a tree model 58.2% at the same false-alarm rate, so the rule goes first.
- **[Office cooling planner](https://github.com/LUOaini1213/office-cooling-planner)** ([live](https://luoaini1213.github.io/office-cooling-planner/)): A daily list for the engineer who runs an office building's air conditioning, from public one-minute data on a building in Bangkok. On 1,154 restarts after lunch, one fixed head start per area averaged 11.9 minutes and was on time 99.3% of the time. No engineer has used it, and no energy saving is claimed.
- **[Air-quality data checks](https://github.com/LUOaini1213/sg-env-monitoring-qa)**: 997 live PM2.5 readings were later revised by 10 µg/m³ or more, and no detector reliably beat simple rules.

### Vehicle safety and driver assistance

- **[Emergency braking on a CAN bus](https://github.com/LUOaini1213/can-bus-analyzer)**: 41 generated test cases on a virtual bus: 38 pass and 3 fail. Toy vehicle model.
- **[Emergency-braking regulation tests](https://github.com/LUOaini1213/r152-aeb-scenario-tests)**: The same braking function in simulated UN R152 scenarios: it meets the impact-speed limits, but misses the 5 m/s² braking demand at 12 of 19 points.
- **[Highway assist tests](https://github.com/LUOaini1213/r171-dcas-highway-assist)**: A self-written highway assist, tested against 50 of 55 listed requirements in 775 simulated cases; 2 of 130 checks still fail.
- **[Driver distraction warnings](https://github.com/LUOaini1213/dms-distraction-warning-tests)**: 56 requirements from regulations and safety ratings, 40 of them tested; 86 of 96 protocol cases pass and 10 do not apply. Synthetic gaze data.
- **[Driver assistance for six markets](https://github.com/LUOaini1213/adas-localization-feasibility)**: What must change for each export market: an 88-row clause matrix and a sensor feasibility calculator.
- **[Over-the-air update campaigns](https://github.com/LUOaini1213/ota-r156-campaign-planner)**: Simulated staged rollouts with injected faults on a synthetic fleet; the vehicle client rejects all 14 attacks and survives 249 power cuts in tests.
- **[Automated-driving and driver-assistance crash reports](https://github.com/LUOaini1213/nhtsa-sgo-odd-analysis)**: Where and when reported US crashes happen. Descriptive only: the data does not say how far the cars drove.
- **[Smart features for Malaysia](https://github.com/LUOaini1213/malaysia-smart-feature-benchmark)**: 7 car models by 23 features, with 110 of 161 cells backed by a source.
- **[Air-taxi collision avoidance](https://github.com/LUOaini1213/evtol-daa-sim)**: Across 6,000 synthetic encounters, avoidance cuts loss of separation from 21.2% to 0.3% at best.

<a name="ai"></a>

## AI and product · AI 与产品

### Assistants and agents

- **[Civil Buddy](https://github.com/LUOaini1213/civil-buddy)**: AI workbench for civil, construction and tender work. Code computes where each crate goes and how many containers are needed; a person confirms high-risk work.
- **[Civil Buddy for façade contractors](https://github.com/LUOaini1213/civil-buddy-sme)**: Links a tender's logistics clauses to the packing plan and hands what the plan cannot answer to a person. Team entry, 3rd in the SME category of the NUS-ISS Show Me Your Agents Hackathon 2026.
- **[Counterask](https://github.com/LUOaini1213/counterask-webmcp)** ([live](https://luoaini1213.github.io/counterask-webmcp/)): A shop whose search tool asks back when the answer would be a guess. On test sentences written by language models that had never seen it, the right product is in the top ten 92% of the time, up from 78% before three rounds of repair.
- **[Glass Box](https://github.com/LUOaini1213/track1)**: Every agent run as a timeline, with known secret patterns masked and trace delivery that resumes after a crash. Proof of concept.
- **[Workplace assistant](https://github.com/LUOaini1213/workplace-ai-assistant)**: Cited answers and digests over a public mailing list, and tool calls that a person confirms, on a mock calendar and task list. The best local model passes 61 of 74 tasks.
- **[Ask the bus map](https://github.com/LUOaini1213/sg-transit-geo-assistant)**: Plain-English questions become checked, read-only SQL and a map layer. Best local model: 22 of 26 test questions.
- **[Ask the Plan](https://github.com/LUOaini1213/sg-masterplan-assistant)** ([live](https://luoaini1213.github.io/sg-masterplan-assistant/)): Questions about Singapore's Master Plan 2025 in plain English become a map, a table and the query, for the whole island. In its last test of 180 everyday questions it read 124 of 144 as meant and refused 34 of the 36 it cannot answer.
- **[Ask delivery data](https://github.com/LUOaini1213/ask-delivery-data)** ([live](https://luoaini1213.github.io/ask-delivery-data/)): One-sentence questions, in Chinese or English, over 99,441 public orders from Brazil; it asks back when something is unclear. On 60 unseen questions, 2 answers were wrong but looked right, against 16 when the same small model writes the SQL itself. On 40 everyday phrasings it missed its own 5% limit.
- **[Building-code search](https://github.com/LUOaini1213/fm-knowledge-assistant)**: Quotes the passages that may answer a question, with the clause and the PDF page. On 50 everyday questions set aside for one final test, the right sentence was among the results for 28.
- **[EDA Copilot](https://github.com/LUOaini1213/eda-copilot)**: Answers chip-design flow questions with the source passage, or stops and says why; 14 of 20 on questions kept out of tuning. No language model.
- **[ByteSize](https://github.com/LUOaini1213/track4)**: A shopping agent that decides when it has asked enough: 60 more first-place hits over 800 simulated sessions than without its extra questions, for slightly longer dialogues. No LLM calls.
- **[Parcel service assistant](https://github.com/LUOaini1213/parcel-sales-assistant)** ([live](https://luoaini1213.github.io/parcel-sales-assistant/)): A Chinese chat assistant for a fictional cross-border parcel service. A program keeps the prices and the steps, a small local model does the talking: 48 of 70 scripted customer talks done right, against 32 for the model alone, but below the 80% set in advance.
- **[LLM as approver](https://github.com/LUOaini1213/ce5212-llm-coordinator)**: Course project: rules propose, the model only approves. In one simulated run, 76% of 180 control steps had nothing to approve; it said yes to all 43 others.

### Model evaluation and performance

- **[LLM judge experiments](https://github.com/LUOaini1213/llm-eval-experiments)**: Five small judges and their juries on 400 answers with known truth. The best single judge, given a reference answer, gets 93.2% right, and no jury clearly beat it.
- **[NAVSIM ability ladder](https://github.com/LUOaini1213/navsim-ability-ladder)**: What a driving planner gains from a map, object boxes and a learned speed, on 12,146 scenes.
- **[fp16x3 Transformer](https://github.com/LUOaini1213/fp16x3-transformer)**: FP32-class accuracy from FP16 tensor cores: 2.875× median speedup over the reference on a T4, most of it from fused attention.
- **[Speech recognition in street noise](https://github.com/LUOaini1213/on-device-asr-check)** ([live](https://luoaini1213.github.io/on-device-asr-check/)): Mandarin models that run on the device, compared and then trained further on noisy speech. The large one gets 18.5% of the characters wrong in strong noise instead of 20.3%, on 250 new sentences. The small one missed its goal, and part of its gain comes from training speech that resembles the test. Noise mixed in by computer.
- **[vLLM on cards without tensor cores](https://github.com/LUOaini1213/vllm-sm75-throughput)**: In fp16 on a GTX 1650, throughput falls 10.9× between one and two requests. Missing tensor cores are the likely cause, not a proven one.
- **[Fused LayerNorm in CUDA](https://github.com/LUOaini1213/cuda-fused-layernorm)**: A hand-written kernel against Triton on the same card: slower in all 12 cases.
- **[RecAgent](https://github.com/LUOaini1213/recagent-techjam2026-track2)**: A model proposes, codes and scores ranking experiments: 0.6015 on test against a 0.5946 baseline.

### Vision

- **[Building-site safety camera](https://github.com/LUOaini1213/site-camera-checks)**: Points out people without a hard hat or vest in site video, for a person to confirm. In a single test on 18 unseen films it found 78% of 370 heads without a hard hat and wrongly flagged 3.6% of 443 hard-hat sightings.
- **[Workplace injury numbers: real change or chance?](https://github.com/LUOaini1213/sg-workplace-injury-changes)**: Tests 35 changes in Singapore's injury report for the first half of 2026. Only two, minor injuries and occupational diseases, are clearly more than chance; the rate of major injuries has fallen by 3.8% a year since 2022. [Page](https://luoaini1213.github.io/sg-workplace-injury-changes/) to check any two numbers.
- **[Driving scene in 3D](https://github.com/LUOaini1213/driving-3dgs)** ([live](https://luoaini1213.github.io/driving-3dgs/)): Eight seconds of road video rebuilt as a scene you can move through in the browser.
- **[Traffic camera analytics](https://github.com/LUOaini1213/sg-traffic-camera-analytics)**: Fine-tuning lifts mAP50 from 0.413 to 0.539 on cameras the detector never saw, but a second training run reached only 0.477. The test set is 65 frames.
- **[Lab report intake](https://github.com/LUOaini1213/lab-report-intake)** ([live](https://luoaini1213.github.io/lab-report-intake/)): A photo of a paper lab report becomes a table that a person checks. On 60 unseen synthetic sheets, 94.3% of the fields were read right and no wrong value went through without a flag. No real patient sheet was used.
- **[RepostGuard](https://github.com/LUOaini1213/tiktok-techjam-2026-track5)**: Spots AI-generated images after compression, crops and noise: AUC 0.904 on the latest sealed test, 0.820 on an unseen generator. It sends 87% of views to a person.

### Product, service design and security

- **[Short-video slot strategy](https://github.com/LUOaini1213/short-video-strategy-lab)** ([live](https://luoaini1213.github.io/short-video-strategy-lab/)): What to show in the random slot of a video feed, on public data: by offline estimate, picking well-rated videos raises long views from 9.0% to about 20%. Ends in a one-page proposal and a test plan; never run online.
- **[What drivers complain about](https://github.com/LUOaini1213/driver-app-voice)**: Bad App Store reviews of four delivery apps for drivers in eight Asian markets, the most common complaints with ranges, and three small pilots to try. AI-drafted labels, not yet checked by a person.
- **[Kitting board for data-centre racks](https://github.com/LUOaini1213/dc-kitting-board)** ([live](https://luoaini1213.github.io/dc-kitting-board/)): Shows which batches of racks still lack parts and when they can be installed. On simulated data, a simple rule for sharing scarce parts lifts racks installed on time from 48.2% to 64.2%, while those at least four weeks late rise from 4.5% to 15.0%.
- **[Room layout from one sentence](https://github.com/LUOaini1213/room-layout-assistant)** ([live](https://luoaini1213.github.io/room-layout-assistant/)): Say the room size and the furniture in Chinese and get a layout to turn, drag and rearrange. On 60 AI-written tasks a small local model that places the furniture itself passes 2; when it only listens and a solver does the placing, 50 pass. Fixed rules pass 39. It still mishears new wording often.
- **[Storyboard to clip](https://github.com/LUOaini1213/storyboard-to-clip)** ([live](https://luoaini1213.github.io/storyboard-to-clip/)): One sentence becomes four pictures and a short clip. The job queue came through 23 server kills without paying twice for a picture; a plain loop with one fixed key per picture did as well. All money is simulated.
- **[E-service usability review](https://github.com/LUOaini1213/hsa-eservice-ux-review)** ([live](https://luoaini1213.github.io/hsa-eservice-ux-review/)): 26 issues in two public medical-device services, and a prototype of the worst-rated flow that halves modelled task time for one type of user. Not yet tested with users.
- **[E-service product backlog](https://github.com/LUOaini1213/hsa-eservice-agile-backlog)** ([live](https://luoaini1213.github.io/hsa-eservice-agile-backlog/)): 34 user stories, 53 acceptance scenarios and a release plan for a proposed web page that shows which licences and fees apply to a medical device; 31 of the scenarios run automatically against a prototype. Assumed team, no real sprint.
- **[Player feedback reports for strategy games](https://github.com/LUOaini1213/strategy-game-feedback)** ([live](https://luoaini1213.github.io/strategy-game-feedback/)): 2,700 public App Store reviews sorted into 10 problem types, with a weekly report and an alarm for sudden rises. On 240 later reviews a small local model scores a macro F1 of 0.80, a keyword list 0.58. Reference labels were made by an AI assistant and are not yet checked by a person.
- **[Smart-home app needs](https://github.com/LUOaini1213/smart-home-app-needs)** ([live](https://luoaini1213.github.io/smart-home-app-needs/)): 1,411 public low-star App Store reviews of eight smart-home, camera and router apps in six countries, sorted into 10 problem types and turned into a product requirement. Hard-to-use or missing functions and crashes are close to level at the top, about 26% each. Reference labels were made by an AI assistant and not yet checked by a person.
- **[App review analysis](https://github.com/LUOaini1213/keeta-review-voc)** ([live](https://luoaini1213.github.io/keeta-review-voc/)): 2,572 public App Store reviews of one food-delivery app in 7 markets, at most the latest 500 each. Customer service leads the complaints in 5 of the 6 markets with enough data.
- **[Pool-robot app reviews](https://github.com/LUOaini1213/pool-robot-voc)**: 1,301 public App Store reviews of six pool-cleaner apps. App failures, lost connections and log-in trouble lead the low ratings, too close together to rank.
- **[Security review of four repositories](https://github.com/LUOaini1213/oss-security-review)**: Six scanners over my own projects, every hit read, fixes pushed to three.
- **[AI engineering questions in Chinese](https://github.com/LUOaini1213/ai-engineering-interview-questions-company-wise-zh)**: Chinese translation of a public question list (Apache-2.0).

<a name="data"></a>

## Data and logistics · 数据与物流

### Logistics and trade

- **[Logistics stress monitor](https://github.com/LUOaini1213/sg-logistics-resilience-monitor)** ([live](https://luoaini1213.github.io/sg-logistics-resilience-monitor/)): 17 early signals from public data for Singapore's logistics sector, back-tested on 8 disruptions: 0.79 false alarms per signal per year in the 2023 to 2026 test period. Data to October 2026, not a live feed.
- **[Delivery routing](https://github.com/LUOaini1213/delivery-vrptw)**: Column generation proves all 56 Solomon problems with 25 customers optimal, and 52 of 56 with 50 customers in 300 processor seconds each; the slowest step runs in Rust with identical answers. A search heuristic covers 100 customers, then simulated drone delivery days.
- **[Last-mile delivery times and dispatch](https://github.com/LUOaini1213/last-mile-eta-dispatch)** ([live](https://luoaini1213.github.io/last-mile-eta-dispatch/)): Delivery times estimated from 206,000 real parcel records: 72.3 minutes off on average, 4.2% better than the best simple rule. In a simulation, sending parcels in small batches raised on-time delivery by 3.1 points to 87.9%.
- **[Warehouse and stock policy](https://github.com/LUOaini1213/global-logistics-ops)**: Slotting saves 23% of walking on real orders against random placement, not the 49% seen on synthetic ones; plus stock policy, landed cost and returns.
- **[Supplier quote comparison](https://github.com/LUOaini1213/supplier-quote-compare)** ([live](https://luoaini1213.github.io/supplier-quote-compare/)): Turns quotation emails into one table by landed cost, and asks for missing terms before ranking anyone. In a one-time test on 40 simulated suppliers it read 97.9% of the stated terms correctly but found only 15 of 18 missing ones, below the 90% mark set in advance.
- **[Tote-robot warehouse study](https://github.com/LUOaini1213/tote-robot-warehouse-planner)** ([live](https://luoaini1213.github.io/tote-robot-warehouse-planner/)): Two years of real orders from a UK wholesaler, simulated day by day: 7 robots finish 95.3% of the first year's days on time, but at assumed equipment prices the payback is 22 years, so the advice is not to buy.
- **[Warehouse network for faster delivery](https://github.com/LUOaini1213/ecommerce-warehouse-network)** ([live](https://luoaini1213.github.io/ecommerce-warehouse-network/)): On 29,490 real orders from a marketplace in Brazil, handing parcels over by the next working day would cut average delivery from 10.0 to 8.8 days at the same freight. A pilot warehouse in Rio, paid per parcel, comes next if a day saved is worth 6.6 reais. Warehouse fees are assumed.
- **[Berth and crane planning](https://github.com/LUOaini1213/port-berth-crane-scheduling)**: 21 of 25 generated cases solved to proven optimum; total cost is 14 to 48% below first come, first served, depending on the number of ships.
- **[Ship, yard and train planning](https://github.com/LUOaini1213/rail-sea-intermodal-scheduling)** ([live](https://luoaini1213.github.io/rail-sea-intermodal-scheduling/)): Which train each shipment takes, where it waits, and what to change when a ship is late. On 15 generated cases, 12 to 15% cheaper than the best simple rule tried.
- **[Ship schedule for a gas terminal](https://github.com/LUOaini1213/lng-terminal-adp)** ([live](https://luoaini1213.github.io/lng-terminal-adp/)): Drag a ship to another day and see the tank level, the berth clash and the rule in the way. Fictional terminal, rules from published documents.
- **[Dry bulk voyage desk](https://github.com/LUOaini1213/dry-bulk-voyage-desk)**: An Excel workbook for one ship and three made-up cargoes: what each voyage earns per day, laytime and demurrage line by line, and a check that finds all seven planted errors in a demurrage claim.
- **[Shipping schedule assistant](https://github.com/LUOaini1213/shipping-schedule-assistant)**: Answers with a citation or refuses; 10 of 18 unseen answerable questions exactly right. Invented schedule.
- **[Cross-border quotation kit](https://github.com/LUOaini1213/cross-border-solution-kit)**: A shipment request becomes costed route options and a quotation. Freight rates are illustrative.
- **[Customs onboarding checks](https://github.com/LUOaini1213/brokerage-onboard-assist)**: The readiness check flags 82.6% of shipment holds, an upper bound because the data is synthetic.
- **[Oil trade clearing checks](https://github.com/LUOaini1213/swap-clearing-checks)**: Compares the three records of each simulated oil trade: 1,156 of 1,159 planted mistakes found, with 8 false alarms in 10,000 trades.
- **[Waste collection planning](https://github.com/LUOaini1213/sg-waste-collection-ai)** ([live](https://luoaini1213.github.io/sg-waste-collection-ai/)): Routing, bin forecasting and simulation. On 486 real bins in Slovakia, the forecast of how full a bin is misses by 7.0 percentage points, against 8.4 for the best simple baseline.
- **[New-product allocation](https://github.com/LUOaini1213/new-product-allocation)**: Splitting first stock by marginal value is worth 0.95% more than splitting it by past sales, on public retail data with assumed costs; the forecast does not clearly beat a median.

### Factories and batteries

- **[Job shop scheduling](https://github.com/LUOaini1213/job-shop-scheduling)** ([live](https://luoaini1213.github.io/job-shop-scheduling/)): 50 of 53 public benchmark problems solved to proven optimum. After a breakdown or a rush order, a new plan finishes 3.2% earlier on average than the best simple repair.
- **[Replanning after a machine stops](https://github.com/LUOaini1213/manufacturing-planning-agent)** ([live](https://luoaini1213.github.io/manufacturing-planning-agent/)): Compare plans from one snapshot, keep finished work, confirm, continue. Small synthetic example, no language model.
- **[Fab capacity, four ways](https://github.com/LUOaini1213/fab-capacity-planner)**: People, not machines, limit a simulated five-machine teaching fab: 60.9 lots started a week, against 88.2 if staff were unlimited.
- **[Fab process control](https://github.com/LUOaini1213/fab-process-control)**: On real sensor data, unsupervised alarms rank failures no better than chance. Control and experiments run on a simulator.
- **[Cleanroom and chiller plant](https://github.com/LUOaini1213/fab-facilities-hvac)**: Cooling calculations, and fault detection on a simulated chiller plant; trained on July to December and tested on January to June, it raises false alarms in 39% of the fault-free hours.
- **[Power, water and gas for a chip fab](https://github.com/LUOaini1213/fab-utility-forecast)**: Nine utilities over 16 quarters for a made-up plant, and a monthly electricity forecast for Taiwan's electronics industry, published before the official figures.
- **[Tool hookup planner](https://github.com/LUOaini1213/tool-hookup-planner)**: 52 utility connections routed in 3D through a synthetic sub-fab without a clash, then costed and scheduled.
- **[Lot tracing and defects](https://github.com/LUOaini1213/mini-mes-quality)**: Both planted causes found in 80% of 20 random runs. Real circuit-board images, synthetic factory records.
- **[Battery life prediction](https://github.com/LUOaini1213/battery-early-warning)**: From the first 100 cycles of 124 public cells: the best of three rebuilt models is off by 92 and 171 cycles on the two test sets, against 91 and 173 in the paper.
- **[Battery alerts in real time](https://github.com/LUOaini1213/battery-stream-alerts)**: Redpanda (a Kafka-compatible message broker), Flink and ClickHouse; the alerts are identical after a forced crash. Four lab cells replayed.

### Data platforms and analysis

- **[Car registration warehouse](https://github.com/LUOaini1213/malaysia-auto-ask)**: 1.44 million official records, counted with Hive. A separate Python pass checks the counts, and MySQL serves them through fixed SQL.
- **[Traffic data lakehouse](https://github.com/LUOaini1213/sg-traffic-lakehouse)**: 3.6 million rows with no duplicate key after three forced crashes; two engines give the same tables.
- **[Transit open-data API](https://github.com/LUOaini1213/sg-transit-cloud-api)**: Serverless and deployed by Terraform, to a local cloud emulator rather than a real account.
- **[Early warning for course dropouts](https://github.com/LUOaini1213/learning-analytics-oulad)**: 10.7 million rows of daily clicks on a learning platform, replayed week by week; in one test intake, 78% of the students flagged first at day 28 were truly at risk, against 41% overall. UK distance learning.
- **[Jobs and skills](https://github.com/LUOaini1213/sg-jobs-skills-insights)**: 1,977 Singapore job roles linked to occupations, vacancies and wages. A text matcher ranks the official occupation code first for 45% of the 1,248 roles that have one.
- **[Visitor arrivals forecast](https://github.com/LUOaini1213/sg-visitor-arrivals-forecast)**: For Singapore, machine learning ties simple baselines 1 to 12 months ahead, and its 80% intervals held only 72.5% of the time after the borders reopened.
- **[Stress from a wrist sensor](https://github.com/LUOaini1213/wearable-stress-hrv)**: On 15 people in a public dataset, wrist heart rate is 1.6 bpm off a chest ECG on average but usable in only 19% of stress-task windows. Stress detection scores F1 0.87 to 0.94; a rule that only reads the clock gets 0.98, because the calm part always came first.
- **[LP and MIP from scratch](https://github.com/LUOaini1213/lp-mip-from-scratch)**: My own solver, checked against HiGHS on every instance. On toy fleet problems, one way of writing the equations takes 1 search node and the other 21 to 31.
