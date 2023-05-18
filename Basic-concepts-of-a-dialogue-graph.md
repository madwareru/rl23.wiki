### Basic concepts of a dialogue graph

1. Any dialogue graph should have at least one entry point node, one phrase node, one transition node and one end dialogue node
<img width="699" alt="изображение" src="https://github.com/madwareru/rl23/assets/29083023/81baca2c-80f2-4c14-a7ec-33baddafa458">

2. The entry point serves a purpose of the window from usual gameplay stage to the dialogue with NPC. 
The dialogue could have as many of entry points as you like, and what entry point to choose is determined by the condition input port. 
If there are two entry points with a successful condition check, the first of them will be chosen, so it's better to avoid such situation by doing a wise choice of conditions
<img width="859" alt="изображение" src="https://github.com/madwareru/rl23/assets/29083023/4c4387b9-19c1-411e-8875-50148c878195">
