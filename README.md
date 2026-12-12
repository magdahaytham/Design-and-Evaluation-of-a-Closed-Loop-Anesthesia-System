# Design and Evaluation of a Closed-Loop Anesthesia System With Robust Control and Safety System

## 1. Paper Information

- **Title:** Design and Evaluation of a Closed-Loop Anesthesia System With Robust Control and Safety System.
- **Authors:** Nicholas West, Klaske van Heusden, Matthias Görges, Sonia Brodie, Aryannah Rollinson, Christian L. Petersen, Guy A. Dumont, J. Mark Ansermino, and Richard N. Merchant.
- **Year:** 2018 (Published online in 2017).
- **Journal:** Anesthesia & Analgesia.
- **Volume:** 127, Issue 4, Pages 883–894.
- **DOI:** https://doi.org/10.1213/ANE.0000000000002663
- **System:** iControl-RP.
- **Main Topic:** Robust closed-loop control of Propofol and Remifentanil with an integrated infusion Safety System.

## 2. Problem Statement

The study addresses the challenge of maintaining a stable and adequate depth of hypnosis during general anesthesia while dealing with interpatient variability and changing surgical stimulation.

Two main drugs are involved:

- **Propofol:** Used to maintain the desired level of hypnosis.
- **Remifentanil:** Used to provide analgesia and reduce responses to surgical stimulation.

Traditional anesthesia control systems may struggle to respond adequately to rapid changes in surgical stimulation and patient responses.

The system must achieve several objectives:

- Maintain a stable depth of hypnosis.
- Handle interpatient variability.
- Respond to rapid changes in surgical stimulation.
- Prevent unsafe drug infusion levels.
- Provide transparent system behavior and allow anesthesiologist intervention.

**Main Objective:** Design and evaluate a robust closed-loop anesthesia system capable of automatically controlling Propofol and Remifentanil infusions using WAVCNS feedback while maintaining predefined drug safety constraints.

## 3. System Architecture

The proposed system is called **iControl-RP**.

It consists of the following components:

### A. NeuroSENSE EEG Monitor

The NeuroSENSE monitor processes EEG signals and provides the WAVCNS (Wavelet-based Anesthetic Value for Central Nervous System Monitoring) index.

WAVCNS is used as feedback to estimate the patient's Depth of Hypnosis (DoH).

- WAVCNS = 0: Isoelectric EEG.
- WAVCNS = 90–95: Typical awake patient values.
- WAVCNS = 40–60: Normal clinical range.
- Default target setpoint: 50.

### B. Drug Infusion Pumps

Two separate infusion pumps are used:

- Propofol infusion pump.
- Remifentanil infusion pump.

Their infusion rates are automatically adjusted by the iControl-RP system.

### C. Controller

The system uses different control strategies for the two drugs:

- Propofol: Robustly tuned PID controller.
- Remifentanil: Target-Controlled Infusion (TCI) in Phase I and automatic Mid-Ranging Control in Phase II.

### D. Infusion Safety System

The safety system monitors estimated effect-site drug concentrations and applies predefined safety constraints.

Its main functions include:

- Preventing drug concentrations from exceeding predefined safety limits.
- Handling unreliable WAVCNS feedback.
- Switching to fallback or TCI modes when necessary.
- Providing visual warnings and audible alarms.
- Allowing anesthesiologist intervention when required.

### E. User Interface

The interface displays:

- WAVCNS measurements.
- Burst Suppression Ratio (BSR).
- Propofol and Remifentanil infusion rates.
- Estimated effect-site concentrations.
- System warnings and safety messages.

## 4. Controller Design and Tuning

**Main Control Approach:** Robust PID + Mid-Ranging Control.

### A. Propofol Controller – Robust PID

Propofol is controlled using a robustly tuned PID algorithm.

The controller receives the measured WAVCNS and compares it with the anesthesiologist-defined target setpoint.

The PID controller consists of:

| Component | Function |
|---|---|
| Proportional | Responds to the current control error |
| Integral | Accounts for accumulated error |
| Derivative | Responds to the rate of error change |

The robust control design considers patient variability to maintain system stability and acceptable performance across the intended patient population.

### B. Remifentanil Controller – Mid-Ranging Control

In Phase II, automatic Remifentanil control was introduced using a Mid-Ranging Controller.

The approach uses two actuators with different response characteristics:

- **Propofol:** Slow actuator responsible for maintaining baseline hypnosis.
- **Remifentanil:** Fast actuator responsible for counteracting rapid WAVCNS increases associated with surgical stimulation.

The controller combines a slow actuator with a large operating range and a fast actuator with a smaller range.

Both drug infusion rates are updated every 5 seconds.

### C. Controller Design Process

**Phase I – Data Collection and Design**

- Propofol was controlled using Robust PID.
- Remifentanil was administered through adjustable TCI.
- The anesthesiologist selected the Remifentanil target.
- Collected data were used to identify patient models and quantify WAVCNS measurement noise.
- These data helped define the design requirements for Phase II.

**Phase II – Automated Dual-Drug Control**

- Propofol continued to use Robust PID.
- Remifentanil was automatically controlled using Mid-Ranging Control.
- Robust control techniques were used to account for patient variability and drug interactions.

**Note:** This study does not use Reinforcement Learning or Neural Network training. Its controller is designed using robust control engineering principles rather than Machine Learning training.

### D. Safety Constraints

The system applies predefined upper and lower effect-site concentration limits.

| Drug | Lower Bound | Upper Bound |
|---|---:|---:|
| Propofol | 1.5 µg/mL | 8 µg/mL |
| Remifentanil | 1 ng/mL | 15 ng/mL |

The constraints are adjustable by the anesthesiologist.

The system uses:

- Schnider PK Model for Propofol.
- Minto PK Model for Remifentanil.

When feedback becomes unreliable or safety constraints are reached, the safety system applies appropriate fallback actions and alerts the anesthesiologist.

## 5. Testing Methodology

The researchers conducted a prospective two-phase clinical feasibility study involving real patients undergoing elective surgery.

### A. Phase I – Initial Evaluation

- Propofol was controlled using Robust PID.
- Remifentanil was administered using adjustable TCI.
- The anesthesiologist adjusted the Remifentanil target.
- Data were collected to support the design of the automatic Remifentanil controller.
- 52 patients were included in the final analysis.

### B. Phase II – Automated Control

- Propofol continued to be controlled using Robust PID.
- Remifentanil was automatically adjusted using Mid-Ranging Control.
- Both drugs were controlled through the closed-loop system.
- 75 patients were included in the final analysis.

### Clinical Study Details

| Parameter | Details |
|---|---|
| Study Location | Royal Columbian Hospital, Canada |
| Initial Enrollment | 150 patients |
| Analyzed Patients | 127 patients |
| Phase I | 52 patients |
| Phase II | 75 patients |
| Patient Population | Adults, ASA I–III |
| Study Type | Two-Phase Clinical Feasibility Study |
| Feedback Signal | WAVCNS |
| Controller Update Interval | 5 seconds |

### Evaluation Metrics

- Global Score: Overall controller performance indicator.
- Time Within ±10 of Setpoint: Percentage of maintenance time within the target range.
- MDAPE: Median Absolute Performance Error.
- MDPE: Median Performance Error.
- Wobble: Variability in controller performance.
- Safety Bound Activation: Frequency of reaching predefined drug concentration limits.
- Burst Suppression Ratio (BSR).
- Hemodynamic Interventions.

**Testing Type:** Real-patient prospective clinical testing, not simulation-only testing or retrospective evaluation.

## 6. Results and Performance

### A. Controller Performance

Adding automated Remifentanil control improved overall controller performance.

| Metric | Phase I | Phase II |
|---|---:|---:|
| Global Score | 18.30 | 14.64 |
| WAVCNS Within ±10 of Setpoint | 84.3% | 88.2% |
| MDAPE | 8.40 | 7.00 |
| Wobble | 7.20 | 6.05 |

Lower Global Score, MDAPE, and Wobble values indicate better performance.

### B. Drug Consumption

| Metric | Phase I | Phase II |
|---|---:|---:|
| Mean Propofol Dose | 106.3 | 96.4 |
| Mean Remifentanil Dose | 0.102 | 0.150 |

Dose units: µg/kg/min.

Although median Propofol consumption decreased, the difference was not statistically significant (P = 0.098).

Remifentanil consumption increased significantly in Phase II (P < 0.001).

### C. Safety System Results

- Propofol lower safety bound was reached in 81 of 127 cases (64%).
- Propofol upper safety bound was reached in 30 of 127 cases (24%).
- The lower safety bound was active for a median of 2.6% of maintenance time.

These results highlight the importance of safety constraints and the need for further optimization of their thresholds.

### D. Burst Suppression Results

Burst suppression was observed in:

- Phase I: 65% of cases.
- Phase II: 73% of cases.

The difference was not statistically significant (P = 0.431).

### E. Hemodynamic Results

Pharmacological interventions for hypotension were required in:

- Phase I: 25% of cases.
- Phase II: 60% of cases.

This increase was statistically significant (P < 0.001).

### Overall Findings

Adding automated Remifentanil control improved overall controller performance and maintained WAVCNS closer to its target.

However, it did not significantly reduce Propofol consumption or burst suppression, and hypotension requiring treatment occurred more frequently in Phase II.

## 7. Limitations and Future Improvements

1. **No Randomized Controlled Comparison:** The two study phases were not randomized, and patient characteristics and surgical conditions were not fully controlled between phases.

2. **No Significant Reduction in Propofol Consumption:** Improved controller performance did not translate into a statistically significant reduction in Propofol use.

3. **Frequent Safety Bound Activation:** The Propofol lower safety bound was reached in 64% of analyzed cases, suggesting that the safety constraints may require further optimization.

4. **Persistent Burst Suppression:** Adding automatic Remifentanil control did not significantly reduce burst suppression.

5. **Increased Hypotension Interventions:** More patients required pharmacological treatment for hypotension during Phase II.

6. **No Postoperative Outcome Evaluation:** The study did not directly assess postoperative patient outcomes.

7. **Limited Clinical Evaluation:** Larger multicenter randomized controlled trials are needed to establish clinical benefits and evaluate the system further.

### Suggested Future Improvements

- Optimize the drug safety constraints.
- Improve control during burst suppression.
- Reduce hemodynamic side effects.
- Consider hemodynamic measurements as additional feedback variables.
- Further tune the robust PID controller.
- Conduct larger multicenter clinical trials.

## 8. Relevance to Our Project

### Main Idea to Adopt

**Robust PID Controller with an Integrated Safety Layer**

The main contribution of this research is the integration of robust closed-loop control with a dedicated safety system that monitors drug concentrations and prevents unsafe infusion decisions.

### How We Can Benefit

- Design an independent Safety Layer around the controller.
- Define upper and lower safety constraints.
- Validate controller outputs before execution.
- Handle unreliable sensor readings using fallback mechanisms.
- Test controller robustness across different patient models.
- Compare controller performance and evaluate safety separately.

### Connection to Our Project

The research provides a reference for designing a safety mechanism that checks controller decisions before they are executed.

A proposed safety workflow could:

1. Receive the controller's output.
2. Check whether the proposed action satisfies predefined safety constraints.
3. Allow valid actions to proceed.
4. Reject or modify unsafe actions according to the designed safety policy.
5. Generate warnings when intervention is required.

The study also provides a useful reference for evaluating robustness across patients and designing multiple interacting controllers.

**Important:** The study uses Robust PID and Mid-Ranging Control, not Reinforcement Learning. Its main contribution to our project is the Safety Layer, robust control design, and clinical evaluation methodology.

## 9. Reference

West, N., van Heusden, K., Görges, M., Brodie, S., Rollinson, A., Petersen, C. L., Dumont, G. A., Ansermino, J. M., & Merchant, R. N. (2018). Design and evaluation of a closed-loop anesthesia system with robust control and safety system. *Anesthesia & Analgesia, 127*(4), 883–894.

https://doi.org/10.1213/ANE.0000000000002663
