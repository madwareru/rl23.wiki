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

4. The dialogue consists of prhases and transitions. Each phrase is a dialogue screen the player will see. The text is what NPC is saying on this screen. Transitions are the pipes leading to another screens with a help of flow links. The flow always goes from left to right (with one exception which will be covered next). Transitions are basically answers to NPC's prhases. The transition could be conditional, just like an entry point, so it will be visible only if condition is true. The transition could be linked to zero, one or multiple actions. Each action does some mutation in a game world, and then the player goes to a next phrase. The order of actions aren't guaranteed so you shouldn't make any sequential actions in one transition. If you need such a behaviour, it's better to implement a new action node for this with this exact behaviour you needed
![изображение](https://github.com/madwareru/rl23/assets/29083023/f887a6c8-5006-43d0-a45d-ddb67263a0da)



