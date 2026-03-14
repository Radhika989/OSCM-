# Prompts I Used to Build This
## (LUC vs LTC vs L4L — Pharma MRP Project)

---

### Prompt 1 — Starting Fresh, Different from Last Time

> okay so last time i did MRP comparison for LTC vs L4L vs EOQ with electronics. now i need to do a completely different one — this time its about Least Unit Cost (LUC). same kind of project structure but different industry, different product, and the whole focus shifts to when LUC wins. can we do pharma this time? like tablet manufacturing or something

---

### Prompt 2 — Getting the LUC Logic Right First

> wait before we code anything i want to make sure i understand LUC correctly. so LUC is different from LTC right? LTC stops grouping when cumulative holding equals setup cost. but LUC stops when the per unit cost starts going up. so its like as long as adding one more period makes each unit cheaper you keep grouping? is that right? can you explain with numbers

---

### Prompt 3 — Picking the Right Product for LUC

> what kind of demand pattern makes LUC better than LTC specifically? i dont want to just pick any product. i need one where LUC clearly outperforms and i can actually show it in the simulation. also needs multi level BOM otherwise MRP doesnt make sense

---

### Prompt 4 — Product Confirmed, BOM Details

> okay paracetamol tablet batch sounds good. can we make the BOM like — tablet batch at top, then API blend, coating compound and blister pack at level 1, then active ingredient and excipient mix under API blend, and aluminium foil and PVC sheet under blister pack. also the demand should be uneven — like big hospital order weeks mixed with small retail weeks. that way LUC has something to work with

---

### Prompt 5 — The Core Algorithm Question

> i want to understand the exact point where LUC and LTC give different results. like show me a specific example where LTC stops but LUC keeps going. because thats the whole argument of my project — LUC handles spike demand better and LTC misses the big batch opportunity

---

### Prompt 6 — Dashboard Look Should Be Different

> the dashboard should look completely different from my previous one which was dark theme with orange. this time i want something clean and clinical — like white background, teal colors, feels like a pharmaceutical company dashboard. also the font should be different. my last one used that geometric sans serif, maybe something like a serif display font this time

---

### Prompt 7 — LUC Specific Visualization

> LUC has this interesting decision logic where the unit cost curve goes down as you add periods and then comes back up when it gets too expensive. can we have a graph that shows this? like per group, a line showing unit cost at each step of adding future periods. this would visually prove why LUC grouped what it grouped

---

### Prompt 8 — The LTC vs LUC Comparison Graph

> i need a graph or something that shows side by side where LTC stopped and where LUC stopped for the same item. because the whole point of my report is that LTC has this blind spot with big demand spikes right before it stops. like it cant see that a huge batch is coming which would have made grouping much more worth it

---

### Prompt 9 — Scenario Sweep for LUC Conditions

> same as before i need a scenario sweep showing under what setup cost and holding rate LUC dominates. but this time the demand pattern matters too — LUC is specifically better with spike demand. can the sweep also show this somehow. maybe a heatmap where you can see the LUC region clearly

---

### Prompt 10 — Industry Conditions Table

> for my report i need to list which industries and which specific conditions favor LUC over LTC. not made up stuff — it should come from the sweep results and the actual logic. like pharmaceutical where GMP changeovers are expensive and hospital orders create spikes. what other industries fit this same pattern

---

### Prompt 11 — MRP Tables Must Match Academic Format

> make sure all MRP tables have the exact academic columns — gross requirement, scheduled receipt, projected available balance, net requirement, planned order receipt, planned order release. and below the LUC table i want a decision table that shows exactly which weeks got grouped and what the unit cost was at each step. my professor is going to check this

---

### Prompt 12 — The LTC Comparison Side by Side

> can we show the LTC decision table and the LUC decision table for the same item together so you can see where LTC stopped vs where LUC went further. this would be the clearest way to explain the difference in my viva. like professor asks why is LUC better i point to that comparison

---

### Prompt 13 — Parameter Tuning for Maximum LUC Wins

> the active ingredient has unit cost 200 and setup cost 4000. with that kind of ratio LUC should really shine right? because a large hospital batch of 300 units, if you include it in the group the per unit cost drops massively. can we make sure the default data actually shows this clearly in the simulation

---

### Prompt 14 — Final Polish and Business Interpretation

> at the end i need a written interpretation that explains which items benefited most from LUC, why LTC missed those opportunities, and what the practical meaning is for a pharma company. keep it business language, not too textbook-y. something i could actually say in a presentation without sounding like im reading a formula

---

### Prompt 15 — Export and Submission Format

> same export requirements as last time — ZIP with all CSVs, one per item per technique, plus parameter table, cost comparison, and scenario sweep. the CSV should also have the decision explanation column. also the readme should have a proper table comparing when LUC vs LTC vs L4L is best, like a quick reference

---

### Prompt 16 — Final Check

> read through the whole thing and make sure the LUC algorithm is correctly coded — specifically that it stops when per unit cost increases not when holding exceeds setup cost. that distinction is everything. if the logic is wrong the whole project is wrong

---

*These prompts go: understand the concept → pick the right product → define the data → build the algo → visualize the decision → sweep conditions → format for submission.*
