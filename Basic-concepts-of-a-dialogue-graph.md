### Basic concepts of a dialogue graph

1. Any dialogue graph should have at least one _**entry point**_ node, one _**phrase**_ node, one _**transition**_ node and one _**end dialogue**_ node
<img width="972" alt="изображение" src="https://github.com/madwareru/rl23/assets/29083023/47ad45d5-4321-44a5-a433-bd17c76a575a">

***

2. The _**entry point**_ serves a purpose of the passage from usual gameplay stage to the dialogue with NPC. 
The dialogue could have as many of _**entry points**_ as you like, and what _**entry point**_ to choose is determined by the _**condition**_ input port. 
If there are two _**entry points**_ with a successful _**condition**_ check, the first of them will be chosen, so it's better to avoid such situation by doing a wise choice of _**conditions**_
<img width="1081" alt="изображение" src="https://github.com/madwareru/rl23/assets/29083023/cd7e5e63-8f8c-4074-bb71-f67f8c5de2f4">

***

3. There is a three kinds of _**links**_:
* A _**data**_ link (with a circle port shape)
<img width="73" alt="изображение" src="https://github.com/madwareru/rl23/assets/29083023/0b7bf9da-f799-41ec-a940-877082ac31a5">

* A _**phrase flow**_ link (with a triangle port shape)
<img width="125" alt="изображение" src="https://github.com/madwareru/rl23/assets/29083023/88475f92-631f-4f0c-9173-102114f4c7f0">

* An _**action**_ link (with a square port shape)
<img width="73" alt="изображение" src="https://github.com/madwareru/rl23/assets/29083023/162f7cf1-a1d2-45ce-a118-c7cc733109bd">

***

4. The dialogue consists of _**phrases**_ and _**transitions**_. Each _**phrase**_ is a dialogue screen the player will see. The text is what NPC is saying on this screen. _**Transitions**_ are the pipes leading to another screens with a help of _**flow links**_. The flow always goes from left to right (with one exception which will be covered next). _**Transitions**_ are basically answers to NPC's _**phrases**_. The _**transition**_ could be _**conditional**_, just like an _**entry point**_, so it will be visible only if _**condition**_ is true. The _**transition**_ could be linked to zero, one or multiple _**actions**_. Each _**action**_ does some mutation in a game world, and then the player goes to a next _**phrase**_. The order of _**actions**_ aren't guaranteed so you shouldn't make any sequential _**actions**_ in one _**transition**_. If you need such a behaviour, it's better to implement a new _**action**_ node for this with this exact behaviour you needed. The _**end dialogue**_ node could be thought of as a special kind of a phrase which just marks an end of conversation
![изображение](https://github.com/madwareru/rl23/assets/29083023/79c27d25-e180-475d-8981-4ed170f9831c)

***

5. Each _**phrase node**_ hase a _**label**_. You can use it in a special _**goto phrase**_ node to make backward transitions. This could be useful in situations when you want to ask an NPC on several topics.
<img width="1440" alt="изображение" src="https://github.com/madwareru/rl23/assets/29083023/10d71b76-3d2c-42ca-94e9-1dcf2b40cf54">




