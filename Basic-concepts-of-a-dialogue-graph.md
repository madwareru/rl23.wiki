### Basic concepts of a dialogue graph

1. Any dialogue graph should have at least one entry point node, one phrase node, one transition node and one end dialogue node
<img width="699" alt="изображение" src="https://github.com/madwareru/rl23/assets/29083023/81baca2c-80f2-4c14-a7ec-33baddafa458">

2. The entry point serves a purpose of the window from usual gameplay stage to the dialogue with NPC. 
The dialogue could have as many of entry points as you like, and what entry point to choose is determined by the condition input port. 
If there are two entry points with a successful condition check, the first of them will be chosen, so it's better to avoid such situation by doing a wise choice of conditions
<img width="859" alt="изображение" src="https://github.com/madwareru/rl23/assets/29083023/4c4387b9-19c1-411e-8875-50148c878195">

3. There is a three kinds of links:
* A data link (with a circle port shape)
<img width="73" alt="изображение" src="https://github.com/madwareru/rl23/assets/29083023/0b7bf9da-f799-41ec-a940-877082ac31a5">

* A phrase flow link (with a triangle port shape)
<img width="125" alt="изображение" src="https://github.com/madwareru/rl23/assets/29083023/88475f92-631f-4f0c-9173-102114f4c7f0">

* An action link (with a square port shape)
<img width="73" alt="изображение" src="https://github.com/madwareru/rl23/assets/29083023/162f7cf1-a1d2-45ce-a118-c7cc733109bd">


