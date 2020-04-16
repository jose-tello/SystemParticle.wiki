# Particle system

Hi, I am(https://www.linkedin.com/in/jose-luís-redondo-tello-44918b19b/> (Jose L. Redondo Tello), student of the https://www.citm.upc.edu/ing/estudis/graus-videojocs/> (Bachelor’s Degree in Video Games by UPC at CITM). This content is generated for the second year’s subject Project 2, under supervision of lecturer <https://www.linkedin.com/in/mgarrigo/>(Marc Garrigó).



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



### Emitter

- Object pool implemented.
- Randomizer options when throwing particles:
  -  Position.
  - Speed.
  - Acceleration.
  - Rotation speed.
- They move with the particle system respecting their relative positions.



### Particle system:

- Can enable/disable all emitters that it controls (press 1 and 2 in the keyboard).
- Can move all emitters that it controls to your mouse position in the screen (press 3 in the keyboard).



It is able to deal with 9000 particles simultaneously without dropping from 60 FPS in my computer (16 GB Ram DDR4, CPURyzen 3 2200G).



![img](https://lh3.googleusercontent.com/oy5TJ_9kGXW55JgfqRYAafOnmKwVI6fQO_fh4LbsFo2ORRHebUBDifMRsRZvEE2pNyXNzeNGVNlruyP5NFqce5cwVK4RxKoNe8R5ST-yzMdcj_bpjSik7EZt9Ap7fpIop7WG4hNQ_-U)

