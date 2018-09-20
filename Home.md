Welcome to the BennyAndBunny wiki!

This project was part of my final 4th year elective in the SFU Mechatronics Program, where I intended to learn about Reinforcement Learning. Reinforcement Learning has been getting a lot of buzz lately due to the success of Deepmind's AlphaGo and more recently OpenAI's OpenAI Five. 

Due to Reinforcement Learning being a lot of trial and error, I thought running reinforcement learning algorithms on some cute, vacuum-like robots would be perfect since people are already accustomed to vacuum robots bumping all over a house. To my current knowledge, reinforcement learning has not been applied to vacuum robots path planning, so this is uncharted territory.

-----------------------------------

![This is Benny on the far left and Bunny on the far right.](https://i.imgur.com/u0EeEP1.jpg)
These are my lovely robots, Benny and Bunny, nearly completely 3D-printed by my good friend Willy. They are equipped with two 2 x DC motors, 1 x H-Bridge, 2 x PKCell batteries of 2600 mAh and 3.7 V, 1 x LSM303DLHC Compass and Accelerometer (Gyroscope + Accelerometer), 1 x Touch Sensor Front Bumper, and 1 x ESP8266 Microcontroller. The only physical difference between the two robots is that Bunny has an additional touch sensor back bumper.

--------
It turns out all these companies that do AI work in simulation are onto something. Figuring out whether the issue lies in programming bugs, the algorithm itself, or with the physical hardware is to too difficult to dissect when attempting on the physical robot, so algorithms must first be tested in simulation to both iron out programming bugs, but also determine if the algorithm will work for the intended project.

My results showed that the two algorithms I intended to run on the physical robots, namely episodic semi-gradient SARSA and Q-Learning were not going to work on large state-spaces due to local optimum. For the people in reading this that don't know what I just said, let's say I had a room and I placed a mouse that has never been in this room before in the upper left corner of the room. Cheese has been placed at the bottom right corner of the room, but the mouse is unaware of the cheese, but if it explores the room it would surely find the piece of cheese. Now a mouse would likely smell the cheese, making it easy to follow its nose to the prize, but robots have no sense for smell, so robot sometimes never discovers the cheese. 
