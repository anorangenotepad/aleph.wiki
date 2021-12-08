# Introduction
Patches I create/modify for the bees app are contained in the following sections. I will try to keep formatting/style consitent.


## Sequential switch

### Overview
sequential swtich similar to 2hp switch, or (simplified version of) RYO paths

### Flow
<pre><code>METRO  -> TOG (sends 1) -> ACCUM (1,2,3,4) -> Y4/A -> IS (trigger on 1) -> chanSwitch0 (bool)  
(CV    ->)                                    Y4/B -> IS (trigger on 2) -> chanSwitch1 (bool)
(SW[1] ->)                                    Y4/C -> IS (trigger on 3) -> chanSwitch2 (bool)
                                              Y4/D -> IS (trigger on 4) -> chanSwitch3 (bool)</code></pre>