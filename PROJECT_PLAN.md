# Hosting capacity of the IEEE 123-bus feeder: project plan

**Period:** 2 January to 12 February 2027 (6 weeks)
**Goal:** a complete paper draft ready for review
**Tools:** DIgSILENT PowerFactory for all grid studies, Python for machine learning only

## 1. Research question

How much PV, wind and battery capacity can the IEEE 123 feeder host, separately and together? How much more can DER management unlock? Can machine learning predict the result without running the full analysis?

**Contribution (agree by 8 January):** _write one sentence here_

"Machine learning predicts hosting capacity" is not new by itself. Angles to check against the literature: several DER types together, unbalanced phases, the effect of volt-var control, or predictions that avoid the unsafe direction.

## 2. Team

| Person | Main job | Also helps with |
|---|---|---|
| Subash | PowerFactory studies | ML training in week 5 |
| Santosh Kumar Chaudhary | Data set, ML models, testing | Research ideas and gap |
| Prabhat Kumar Chaudhary | Literature, writing, formatting | Checking simulation results |

## 3. Study rules

Use the same rules in every case. Agree on them by 8 January; later changes mean rerunning everything.

| Item | Choice | Agreed |
|---|---|---|
| Voltage limits | 0.95-1.05 pu (ANSI C84.1 Range A) | [ ] |
| Thermal limit | 100% of rating | [ ] |
| Line ratings | Not in the IEEE data; the model uses 400 A for now. Choose real conductor ratings or state it as a limitation | [ ] |
| Load levels | 30% and 100% of the standard IEEE loads | [ ] |
| Load flow | Unbalanced, three-phase | [ ] |
| Regulators | Fixed taps now; decide whether to also test automatic taps | [ ] |
| Inverters | Unity power factor first, then IEEE 1547-2018 volt-var | [ ] |

## 4. DER cases

Each case is run at both load levels.

| Case | DER | Main check |
|---|---|---|
| Base | None | Violations that already exist |
| A | PV | High voltage at low load |
| B | Wind | High voltage at low load |
| C1 | Battery discharging | High voltage at low load |
| C2 | Battery charging | Low voltage and overloads at peak load |
| D | PV + wind | Combined effect |
| E | PV + wind + battery charging | Does storage raise the capacity? |
| F | PV + wind + battery discharging | Worst case for high voltage |
| G | Most limited cases with DER management | Capacity gained by control |

For every bus, record: case, load level, bus, phases, hosting capacity (kW), and **which limit stopped it**.

## 5. Weekly tasks

### Week 1: 2-8 January - base case and rules
- [ ] **Subash:** run the base case at 100% and 30%; record highest voltage, lowest voltage, most loaded line; compare with the published IEEE solution
- [ ] **Santosh:** build a small trial ML pipeline on the earlier PV results (Subash sends the files)
- [ ] **Prabhat:** read the five key papers in section 7; note what each did not do
- [ ] **All:** agree on the study rules and contribution

**Finished when:** sections 1 and 3 are filled in.

### Week 2: 9-15 January - PV
- [ ] **Subash:** find the PV limit by hand at a near, middle and far bus; then run the built-in hosting capacity tool
- [ ] **Santosh:** choose ML inputs, outputs and scenario ranges
- [ ] **Subash and Santosh:** start automating scenarios in PowerFactory
- [ ] **Prabhat:** outline the paper; write the method for the base case and PV

**Finished when:** the hand and tool results agree, or the difference is explained.

### Week 3: 16-22 January - wind, batteries, combinations
- [ ] **Subash:** cases B to F
- [ ] **Subash and Santosh:** run 20 trial scenarios
- [ ] **Prabhat:** check Subash's results; write the literature review

**Finished when:** the 20 scenarios have been checked by hand. Do not run the full data set before this.

### Week 4: 23-29 January - DER management and full data set
- [ ] **Subash:** case G with volt-var, then curtailment or battery control
- [ ] **Santosh:** run and clean the full data set, with help from Subash
- [ ] **Prabhat:** finish the method; choose a journal

**Finished when:** every failed or missing run is explained.

### Week 5: 30 January-5 February - machine learning
- [ ] **Santosh:** baseline model, tests on unseen scenarios, final comparison
- [ ] **Subash:** final grid figures; random forest and gradient boosting models
- [ ] **Prabhat:** write the DER results

**Finished when:** the ML results are final.

### Week 6: 6-12 February - paper
- [ ] **Subash:** check every number in the paper
- [ ] **Santosh:** write the ML results
- [ ] **Prabhat:** introduction, conclusion, abstract, formatting

**Finished when:** all three have read and approved the draft.

## 6. Machine learning rules

- **Inputs:** load level, bus load, phases, distance and impedance to the source, existing DER, base voltage, control mode
- **Outputs:** hosting capacity (kW) and the limiting factor
- Split training and test data by scenario, not by row
- Start simple; use a neural network only if it beats the simpler models
- Report average error, worst error, how often capacity is over-predicted, and speed compared with PowerFactory

## 7. Key papers to read first

1. Statistical Analysis of Feeder and Locational PV Hosting Capacity for 216 Feeders
2. A Model-Free Deep Reinforcement Learning-Based Approach for Assessment of Real-Time PV Hosting Capacity
3. Artificial Intelligence for Hosting Capacity Analysis - A Systematic Literature Review
4. Real-time PV hosting capacity analysis of distribution networks using pilot buses data and neural networks
5. Physics-Informed Graph Reinforcement Learning for Hosting Capacity Maximization in Distribution Networks

## 8. Working together

- Meet once a week: what is done, what is stuck, what is next
- Subash keeps the master PowerFactory project; share it as a `.pfd` export
- A second person checks every key result
- If time runs short, drop volt-watt and neural networks first, not the checking
- Agree on author order in week 1: _write it here_

## 9. Risks

| Risk | What to do |
|---|---|
| A teammate has no PowerFactory licence | Subash runs the cases and shares exported files |
| The base case already has violations, so the tool will not run | Fix or document them in week 1 |
| The full data set takes too long | Use fewer scenarios; time the 20 trial runs first |
| The idea is already published | Settle the contribution in week 1, before the main work |

## 10. Progress log

| Date | Who | What was done | Result or problem |
|---|---|---|---|
| | | | |
