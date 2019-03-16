The definition of a **_unit_** in Engagements 2 and later has not changed from Engagement 1. (It still pertains to [BEEP](http://cobweb.cs.uga.edu/~kyuhlee/publications/ndss13.pdf) loops.)

In Engagements 2 and 3, we no longer report **_unit &rarr; memory_** and **_memory &rarr; unit_** dependencies. Instead, we stream process these dependencies and only report final **_unit &rarr; unit_** dependencies.

In particular, we:

1.	eliminate many dependencies between units and memory locations (and vice versa) when there is no complete **_unit &rarr; memory &rarr; unit_** dependency,

1. 	abstract multiple **_unit &rarr; read &rarr; memory_** dependencies between the same unit and memory instances into a single **_unit &rarr; memory_** intermediate dependency (that is abstracted away, as described below),

1. 	perform the analogous abstraction for **_memory &rarr; write &rarr; unit_** dependencies, and

1. 	abstract each pair of intermediate **_unit 1 &rarr; memory_** and **_memory &rarr; unit 2_** dependencies into a single **_unit 1 &rarr; unit 2_** inter-unit dependency.

Together, these significantly decrease the volume of **_inter-unit dependency_** information reported, without any loss of completeness in causality tracking.