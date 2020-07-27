# Particle system

Hi, I am(https://www.linkedin.com/in/jose-luís-redondo-tello-44918b19b/> (Jose L. Redondo Tello), student of the https://www.citm.upc.edu/ing/estudis/graus-videojocs/> (Bachelor’s Degree in Video Games by UPC at CITM). This content is generated for the second year’s subject Project 2, under supervision of lecturer <https://www.linkedin.com/in/mgarrigo/>(Marc Garrigó).



This particle system was created using SDL library and C++;

## What is a particle system?

A particle system is a collection of independent objects, often represented by a simple shape or dot (definition from https://natureofcode.com/book/chapter-4-particle-systems/).

The fog from a fire, explosions... can be simulated by particle systems like the one i present you.

<img src="https://lh6.googleusercontent.com/iREmt6R98275Q8QkDc5viXz4fVniu3a5RSkaMu1hByjfSviYN_6w2sQL2qFyuJf5dpuSYoeOyHHO6BillM57tqMRQGiTCqruTZAMg3gFSvF5GT_JjczvBn4zAgktyVDmRyyIz-ifx0Y" alt="img" style="zoom:25%;" />



## How does this work?

The particle system is composed primarily of 3 classes.

**·Particle:** Visible element.

**·Emitter:** Throws the particles based on a spawn rate.

-Creates all the particles that it will need when started, then activate the particles when needed and 	  	throw them with the parameters we specify to the emitter.

-Each emitter is responsible for throwing one (and only one) type of particles.

**·Particle system:** Used to store and control the emitters.

​	-If it is moved, the emitters it controls will change position relatively to their position within their particle 	system.

​	-Can be activated and deactivated, making the emitters stop/start trowing particles.



###### To make everything more clear, let me give you an example:

Imagine that our game character creates different dust particles as he walks, that means that he has a particle system attached to him, that moves with the character, and is deactivated when the player isn't walking. This particle system has different emitters, one emitter for each type of particle the player throws when walking.

![Super Mario Run: Análisis y evolución del éxito de Nintendo ...](https://pickaso.com/wp-content/uploads/2017/01/supermario.png)



## About my approach to the problem: 

Later ill talk about the features and what can you do with the particle system. Now let's focus on how it works:





### Particle system:

**Push emitter**: Every emitter created must be pushed to a ParticleSystem emitterVector. If not, the emitter will never be uptated.



**Activate and deactivate**: It calls the functions Activate and Deactivate form the emitters in the emitterVector, wich set a bool in true or false. This bool manages if the emitter can or can not call ThrowParticles() (Explained later).



**Move:** Move(int x, int y), is a function that changes the position of the particle system and its emitters (respecting their relative position to the particle system).





### Emitter:

**Object pool:** As the emitter is the element that throws particles, the first that comes to mind is that this element will be the one that creates the particles when he needs them and the particles will delete themselves when their lifetime reaches 0, well that is not a good approach.

Creating and destroying objects takes time, instead, a good idea is to calculate the maximum amount of particles the emitter will be producing, create them when we create the emitter and just activate the particles when we throw them, and deactivate them when their life reaches 0.

If you want to go in detail about this pattern, i recommend you to check the on line version Game Programming Patterns, it has an object pool dedicated chapter.



**Throw particles:** The core functionality of the emitter, just to be clear:

```
Add to the timer the particles shot per frame (it will usually be a decimal value)

if(timer >= 1) //you have 1 or mor pending particles to throw
{	
	while(you have particles to throw)
		{
		if (particleVector.Activate(Generate...()) == true) //Ill explain later
			particles emited++;
		}
		
		if(you have thrown all the particles you should)
		reset the timer;
		break;
}
```

Activate() checks is the particle is active, if it is, returns false, if not,  activates the particle with the parameters of the function and returns true.

The parameters of the Activate functions are given by the generate functions.



**Generate functions**: These functions are: 

```
//Generate functions, used in ThrowParticles
	float GeneratePosX();
	float GeneratePosY();

	float GenerateSpeedX();
	float GenerateSpeedY();
	
	float GenerateAccelerationX();
	float GenerateAccelerationY();

	float GenerateAngularSpeed();
```

They are used to (if indicated in the constructor) randomly generate values to give to the particles between given values. They are just called in ThrowParticles() when you activate a particle.


**THIS FUCTIONALITY IS NOT IN THE EXERCICES CODE**


**Camera culling**: Particles that are not on the screen will not be rendered.


**Active particles are allways in the begining of the particles array**: That means that when we arrive at a non active particle, we will break the loop. 

The perfomance improvement is really notable when we need to constantlly activate and deactivate the emitters, but it means a lot of changes on the code, and make it a little more complicated, thats why i didn't include it in the exercices code.


### Particle:

Generic code you could find to make any particle, just an object that moves, checks its life time and gets drawn on screen. The only code that you could find unusual is the Activate() function.

**Activate function**: 

```
bool Activate(float x, float y, float speedX, float speedY, float accX, float accY, float angularSpeed);
```

All its parameters are given by the generate functions. And it may be a good moment to ask why we do this, when all the particles are created at the beginning.

First, it makes the code more customizable, you can create setter functions to the emitters, to change the direction or qualities of the particles you throw.

It also allows to move the emitters, without affecting the previously emitted particles and not having to notify the rest of the particles about the position change of their spawn point.

And it makes unnecessary to store the original values of the particle for when it needs to be restarted.





## Features of this particle system:

### Particle

- Speed, acceleration and rotation speed.
- Animation support. (Check file Animation.h).
- The particles get more transparent as their time life gets lower (bool fade inside Particle constructor).
- Particles can also fade to color.
- Camera culling.



### Emitter

- Object pool implemented.
- Randomizer options when throwing particles:
  - Position.
  - Speed.
  - Acceleration.
  - Rotation speed.
- They move with the particle system respecting their relative positions.
- Implemented particle vector ordered.


### Particle system:

- Can enable/disable all emitters that it controls (press 1 and 2 in the keyboard).
- Can move all emitters that it controls to your mouse position in the screen (press 3 in the keyboard).





It is able to deal with 9000 particles simultaneously without dropping from 60 FPS in my computer (16 GB Ram DDR4, CPU Ryzen 3 2200G).
(This is using the exercices code, the full code folder code should be able to deal with 20-25% more particles due to an optimitzation on the animation module).


![img](https://lh3.googleusercontent.com/oy5TJ_9kGXW55JgfqRYAafOnmKwVI6fQO_fh4LbsFo2ORRHebUBDifMRsRZvEE2pNyXNzeNGVNlruyP5NFqce5cwVK4RxKoNe8R5ST-yzMdcj_bpjSik7EZt9Ap7fpIop7WG4hNQ_-U)





## Before you start working on it, please take this in consideration:

### Object pool:

They are quick to iterate, BUT they have a big downside.

The frame you create them you also create ALL the particles it will throw, don't create a lot of big particle systems in the same frame. Also, particle systems don't tend to have a lot of particles, 20-30 should give you nice results for the most things you might want to create, but if you need thousands of particles to reach the desired effect, consider using a plain animation that loops itself.

If must by all means load a lot of big particle systems in the same frame, consider fractioning the creation of particles, for example:

Create the particles you will need when you call the first throw, then, when you need to activate more particles but all of the particles of the vector are active, create new ones. 



### Using delta time here might seem a good idea but...

![img](https://lh3.googleusercontent.com/PutHNQytD21biyVqGbXq1CJJgFGZBhhQ0XyuMtyoFV6EjAOHR0VCF8ThA5-oOHDuL7K2Ga_G4e9t2oBGA2ucxpMM7-LH9CtWFmulMs2QGKEsz0zWhc5H-GN4fmraSwshmGCzyoGGz9s)

All the project movement is in function of dt (time it took between frames, calculated in App.cpp), so when you drop frames the game doesn't seem like it slows down.

But why not here?

Well, if we miss 2 or 3 frames (you load a big zone in the middle of the execution, or need to calculate some heavy logic), you will throw 3 times the particles you should throw that frame, potentially causing more dropped frames, also, as you created all the particles you might need at the constructor of the emitter, but you have thrown the particles of 3-4 frames in only one, you will see as if suddenly the emitter stopped, and it started working again (it looks bad).

So, i recommend you to calculate the particles you will be throwing per frame beforehand, and use that instead of delta time.

But if you don't have dropped frame issues, using delta time might not cause any problem.



### This function shouldn't be like this inside your game:

![img](https://lh3.googleusercontent.com/hXYI2ddzNIrTEnVfiePSXX02r_zFrOvrQIHO0zPbtRjtwyT635i7f0mHb2VbWGWh90Yexhc8G9GIeAKVeUsJuzdPciv6UjRYGWe-6HDF_2r5qbUXfP2YaEc79Gb4pKwKwurCMINuL8M)

Emitters shouldn't be the ones updating the particles, they should just throw them.

The one in charge of Updating the particles should be an entity manager. I'm not gonna go in the insides of it, but here you can get a good introduction about what it is (Actually this system is not used professionally, but it functions well and not hard to implement): https://www.youtube.com/watch?v=ub0DXaeV6hA



## Exercises

### TODO 0

Download the code in the repository and take a look at the Particle system folder and look at its .h files.

Remember to change the project direction to the Game folder and the debug configuration to x86.



### TODO 1

Sum the speed to the position of the particle, do the same with the angular speed and the particle angle.



### TODO 2

Call the function Activate(), and pass the parameters using the Generate...() functions.



### TODO 3

Calculate the max number of particles that you will have simultaneously.

The particle rate * particles life time.



### TODO 4

Create an emitter and push it to the particle system.

You should see your own particle system on the screen right now :D



### TODO 5

Uncomment the extra code, that is a nice example of the different things you can do with this particle system.



![img](https://lh5.googleusercontent.com/KWOpkm2jK6czMj_lYWlMkf4QRnebtSlaf3m8Aw0yDYRxonFF7KIhpyDrh5EDAL7ekaehbY6J5VWNJKZVCIUJ7W1eez2UArNMhgHjj-rNZn6RaNBz2Jl3r71D8V9DfP3Dvv00MnSk5CI)



### Extra:

Implement an entity manager, and make the particles and the particle systems update there.



# Possible improvements

- Change std vectors for std arrays (they are a little bit faster, but are less "flexible" when working with them, but since we just need to iterate a lot of objects, we should prioritize iteration speed). The change will not be very notable thought.
- Using SDL_SetTextureColorMod(), make the color of the particles change depending on their life time.
- Adding camera culling would make a big difference in performance, here is a link to the research a classmate did about the subject: https://ferba93.github.io/Camera-Culling-and-Sprite-Ordering/

## Documentation used:

https://natureofcode.com/book/chapter-4-particle-systems/

https://www.khanacademy.org/computing/computer-programming/programming-natural-simulations/programming-particle-systems/a/a-particle-system

https://processing.org/examples/simpleparticlesystem.html

Game programming patterns.

In case you are really interested in particle systems, cocos2d is a 2D engine, you can take a look at their code and see how they did their particle system:

https://docs.cocos2d-x.org/cocos2d-x/v3/en/other_node_types/particles.html


