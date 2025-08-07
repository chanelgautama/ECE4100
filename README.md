# ECE4100
Advance Computer Architecture

Designed and implemented a trace-driven simulator to evaluate performance of a 5-stage pipelined processor. Extended the baseline scalar pipeline to support an N-wide superscalar architecture with data dependency tracking, hazard stalls, and data forwarding. Integrated branch prediction using both Always-Taken and gshare predictors to reduce control hazards. The project focused on accurate cycle-level timing simulation, testing pipeline behavior under different widths and configurations.

Key Features:
• Data hazard detection and stalling (scalar and superscalar)
• Data forwarding from EX and MEM stages
• Generalized N-wide superscalar pipeline (tested for N=2)
• Branch prediction with Always-Taken and gshare (12-bit history)
• Cycle-accurate timing analysis using committed-path instruction traces
