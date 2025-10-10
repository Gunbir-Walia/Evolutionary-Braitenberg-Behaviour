# Evolutionary-Braitenberg-Behaviour
This project explores the hypothesis that simple agents evolved using microbial genetic algorithms can coherently exhibit a range of intricate behaviours within a simulated environment. However, these behaviours degrade in performance or consistency when transferred to physical robots due to the reality gap between the real world and a controlled simulation.

## Structure of Repository
```
├── Codebase
│   ├── Gunbir_Walia_278894.py
├── Report
│   ├── Final Report.pdf
└── README.md
```

## Procedure 
* Designed and developed a simulated 2D environment in Python to evolve Braitenberg vehicles capable of exhibiting complex, animal-like behaviours using microbial genetic algorithms.
* Engineered agents with minimal cognitive architecture to display a rich repertoire of behaviours, including aggressor, coward, lover, explorer, shy, one-eyed phototaxis, and sequential phototaxis - each evolved through tailored fitness functions aligned with specific behavioural objectives.
* Modelled each agent’s genome as weighted sensor-to-motor connections with independent biases, enabling direct evolutionary optimisation of+ sensorimotor couplings.
* Transferred evolved genotypes to a physical robot using a Raspberry Pi Pico and MicroPython, analysing performance degradation due to the simulation-to-reality gap.
* Addressed real-world embodiment challenges such as sensor noise, hardware asymmetries, and directional sensory constraints, by adapting training conditions and motor bias strategies.
* Explored and critically analysed foundational principles of embodied cognition, active perception, and sensorimotor intelligence, highlighting how emergent behaviour arises from agent–environment interactions rather than internal complexity.

<img width="519" height="390" alt="image" src="https://github.com/user-attachments/assets/440962d9-f423-49b6-9a2f-229f87d537cf" />

