# Flows to walk

Use one case with real values. Spend the most time on the flows that touch the stakes named at the start. For each flow write what is saved at each point, what the person sees, and what is retried. Skip one only with a reason.

| Flow | Ask |
|---|---|
| Normal | What is written, in what order, by which code? |
| Repeated | The same request arrives again: after success, while the first is running, and with different details |
| Simultaneous | Two different requests want the same thing. What do both hold? A check outside the lock can be stale inside it |
| Crash | Stop after each write and each outside call. Who notices, and what restarts it? |
| Unknown result | The other system never answers. "We sent it" is not "they received it". Which mistake is worse: doing it twice or not at all? |
| Failed | What was already changed, and is it put back exactly once? |
| Undone later | Cancel, reverse or correct, in full and in part. How is the original found? |
| Access changes | The person loses permission before, during and after. An employee acts for them. The account or record is closed or deleted |
| Dependency down | Each one in turn, from what step 2 found |
| Switched off | What stops, what must still finish, and what people see. Can they go back to the old way, or only forward? |
| Half rolled out | Old app with new server. Old and new workers together. One person moved and another not |
| Existing data | Rows from before the change: missing or unexpected values, closed or deleted records, the largest real case |
| Seen from outside | Would our own records agree with each other while still being wrong? What independent record would show it? |

**Two paths to the same result** (an old screen and a new one, a manual task and a job) need one shared lock and one shared check. Walk each pair in both orders.
