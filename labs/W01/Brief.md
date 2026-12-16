## Lab 01 · A word under backpressure

The single register starts empty after synchronous reset. Signals are sampled just before the rising edge. No fall-through. A word accepted at an edge can first appear at the output after that edge. Allow replacement when a full stage is consumed. Use a ready/valid stream with no sidebands and a combinational ready path between the two ends of this teaching stage.

| Edge | Offered word | Downstream ready |
|---|---|---|
| 1 | A | 0 |
| 2 | B | 0 |
| 3 | B | 0 |
| 4 | B | 1 |
| 5 | C | 1 |
| 6 | — | 1 |

For each edge, write input ready, output valid and data before the edge, which word enters, which leaves, and the resident word afterwards. Explain what would break if the register loaded on input valid alone. Describe the reset exception. Keep the answer private until your attempt is complete.

Use module stream_stage with inputs clk, rst_n, s_valid, s_data[7:0], m_ready and outputs s_ready, m_valid, m_data[7:0]. During reset ignore transfers and clear occupancy. Data when invalid is unspecified. Never count a simulated offer as an accepted word.

Evidence for the week includes the six rows, your RTL, a self-checking testbench, a failing mutation, a passing run with seed and a short English defense. Until this evidence exists, leave the review open.
