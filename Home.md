**Holonic Cellular Automata (HCA)**

HCA is a _multi-level feedback control simulator_ based on cellular automata (CA).

HCA organises CA into several levels, which interact via: 
1. _aggregate state_ information (bottom-up / micro-macro); and 
1. _adaptation control_ signals (top-down / macro-micro).

CA at different levels execute different rule sets, at different paces. Each CA at a lower level Lk is mapped to a single cell of a CA at a higher level Lk+1. The entire state of a lower CA is aggregated (based on the percentage of its live cells relative to a threshold) and used to set the state of the corresponding cell in a higher CA (live or dead). Conversely, the state of each cell in a higher CA controls the rule adaptation of the corresponding lower CA (live/dead state triggers expansive/regressive rules). 

These interactions are replicated between successive levels, until reaching the topmost level which only executes static rules. 

CA execute in parallel, with aggregate states and adaptation control travelling bottom-up and top-down through the HCA levels.

**Wiki organisation:**
* [videos](https://github.com/adadiaconescu/hca/wiki/videos)
* [data](https://github.com/adadiaconescu/hca/wiki/data)


