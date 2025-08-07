# ECE4100
Advance Computer Architecture

Designed and implemented a 7-stage out-of-order execution pipeline using a trace-driven simulator. Integrated key microarchitectural components including a Register Alias Table (RAT) and Reorder Buffer (ROB) to enable register renaming and precise state tracking. Developed in-order and out-of-order (oldest-ready-first) scheduling policies and ensured in-order commit behavior. Later extended the design to a 2-wide superscalar pipeline for performance evaluation.

Key Features:
• Out-of-order execution with in-order commit
• Register renaming using RAT and ROB structures
• Support for instruction scheduling (in-order & OoO)
• 1-wide and 2-wide superscalar pipeline configurations
• Trace-driven timing simulation with configurable LD latency
