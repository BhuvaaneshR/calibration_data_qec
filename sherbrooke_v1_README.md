# Profile sherbrooke_v1 (version 1.0.0)

Whole-chip noise settings for the simulator, derived from `calibration_v2.csv`
(snapshot `sherbrooke_0_47_0`, ibm_sherbrooke, calibration time 2025-02-26T19:43:10Z,
retrieved 2026-12-17T18:51:10Z, source files `props_sherbrooke__sherbrooke_0_47_0.json` and `conf_sherbrooke__sherbrooke_0_47_0.json`).
Provenance fields are taken from `sources.csv`. Every value in the profile traces to a row of the table.

**Provenance:** every value comes from the archived snapshot. Values are provider reported or derived using the documented transformations and modeling assumptions (see the field table and A1-A6 below). Nothing is synthetic. One snapshot only: no drift or time trends.

## Source field -> profile field

| Source field (table `metric`, `gate`) | Profile field | Conversion | Unit | Provenance |
|---|---|---|---|---|
| `prob_meas1_prep0` (a) | `readout.p_meas1_given_prep0` | none | fraction | provider_reported |
| `prob_meas0_prep1` (b) | `readout.p_meas0_given_prep1` | none | fraction | provider_reported |
| a, b | `readout.matrix_rows_prep0_prep1` | [[1-a, a], [b, 1-b]] (rows = prepared 0/1, columns = read 0/1) | fraction | derived from a, b |
| `readout_length` | `readout.readout_length_ns` | none | ns | provider_reported |
| `readout_error` (average) | not used (kept in table only) | the two directional rates are used instead | fraction | provider_reported |
| `T1`, `T2` | `T1_ns`, `T2_ns` | already ns in the table (raw file in us, x1000) | ns | derived (unit only) |
| `gate_error` for `sx`, `x`, `id` | `one_qubit_gates.<g>.gate_error` and `.depolarizing_param` | param = r * d/(d-1), d=2, i.e. 2r | fraction | provider_reported / derived |
| `gate_error` for `ecr` (ordered pair, IBM order) | `ecr_gates.<first|second>.gate_error` and `.depolarizing_param` | param = r * 4/3 (d=4) | fraction | provider_reported / derived |
| `gate_length` | `duration_ns` | none | ns | provider_reported |
| `gate_length` of `rz` (0) | `rz.duration_ns` | none; virtual gate, error 0 | ns | provider_reported |
| `reset` `gate_error` | not in profile | missing in the source | | missing |
| `frequency`, `anharmonicity` | not in profile | not needed for the noise model | GHz | |

## Modelling assumptions
- **A1** IBM `gate_error` is treated as the average gate error r (= 1 - average gate fidelity), so depolarizing param = r*d/(d-1) (plan p.6).
  *Checked against IBM's docs* ([QPU information](https://quantum.cloud.ibm.com/docs/en/guides/qpu-information)): IBM says the 1-qubit gate error is "measured from randomized benchmarking", the median 2-qubit value is the "average gate fidelity of the two-qubit operation from randomized benchmarking", and the per-edge 2-qubit error comes from "the same batch of measurements". So an RB-based average error is supported. IBM does not state outright that the per-edge number is an average gate *error* (the page words the median as a fidelity), and the page describes current hardware while our file is an archived Feb 2025 snapshot.
- **A2** Gate errors are treated as effective gate-level errors; no extra relaxation channel is added on gates (plan p.6).
- **A3** Readout is directional; no equal-error assumption. (IBM: `readout_error` is the mean of `prob_meas0_prep1` and `prob_meas1_prep0`, same IBM page.)
- **A4** **Qiskit Aer cannot use these 9 ECR gates.** Their reported error is 1.0, which gives depolarizing parameter 4/3. Aer only accepts 0 to 16/15 (about 1.067) for a two-qubit depolarizing error and raises an error above that (tested with qiskit-aer 0.18.4: "Depolarizing parameter must be in between 0 and 1.0666666666666667"). So they have `usable: false` and no parameter in the profile. Pairs: 6|5, 7|6, 8|9, 16|8, 56|52, 56|57, 83|84, 85|84, 92|102. They must be avoided in the layout.
- **A5** Qubits with readout error > 0.2 (6, 57, 64, 84, 92) stay in the profile with `flagged: true`. `flagged: true` is only a warning label: this qubit's row carries a `FLAG:` note in `calibration_v2.csv` because the value looks unreliable. The numbers themselves are unchanged and are still used by the simulator unless someone removes or avoids those qubits. For an ECR gate, `flagged: true` means its error is 1.0 (it is also `usable: false`).
- **A6** Pair keys such as `41|40` list the two qubits in the order IBM gives them (the gate's qubit order in the properties file). Checked against the data: every one of the 144 pairs matches the same order in the device's coupling map, and no pair appears in both directions. IBM's docs do not say which qubit is the "control" or "target" for ECR; they only show that ECR on (q0,q1) and ECR on (q1,q0) are different gates. So do not call the first qubit "control". Just keep the order as given.

## Channels
| Channel | State |
|---|---|
| Readout | enabled |
| Gate (depolarizing) | enabled |
| Idle (T1/T2 relaxation) | **disabled**: needs the circuit's delay durations (plan p.5-6) |

## Checks done
Readout errors and one-qubit gate errors for all 127 qubits, and the 135 usable ECR gates, load into an Aer NoiseModel without error (qiskit-aer 0.18.4). This is a load check of parameter validity only, not a component test.
