# Implementation reports

These files document OpenLane run `RUN_2026-12-09_16-16-47` for the 8 × 32-bit synchronous FIFO on SKY130A.

| File | Result |
|---|---|
| [metrics.csv](metrics.csv) | Standard-cell area of 16,684.8 µm², core area of 24,105.6 µm², and core utilization of 69.22%. |
| [timing-summary.rpt](timing-summary.rpt) | At the 10 ns clock target, worst setup slack was +3.5090 ns and worst hold slack was +0.1084 ns. All nine analyzed corners passed setup and hold under the fallback SDC constraints. |
| [power-nom_tt_025C_1v80.rpt](power-nom_tt_025C_1v80.rpt) | Estimated total power of 2.720919 mW at nominal interconnect, typical process, 25 °C, and 1.80 V. |
