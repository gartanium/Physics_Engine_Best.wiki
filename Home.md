Welcome to my project.

This project was my final project for my College class, Concurrencly and Parallelism. For this project, I created a multithreaded physics engine that simply simulates collisions between circles, and the screen. I use OpenGl and the SDL library. I also used OpenMp for working with threads. I followed Lazy Foo's tutorials to render circles to the screen, which can be found here: http://lazyfoo.net/SDL_tutorials/. Much of my rendering code came from following his tutorials.

To create a quicker program, I used three threads to double the amount of frames I can simulate in one minute. One thread handles the OpenGl code. Another thread handles object and screen collisions. The third thread handles object to object collisions. With the settings listed below, my personal computer reached 62 frames a second when choosing option 2 (three threads). When choosing option 1 and 0, it reached 32 frames a second.

When the program begins, it asks for several different options. 

Threading options:
* Option 0: Single threaded.
* Option 1: Two threads.
* Option 2: Three threads.

For good results please choose the following settings: 

MaxVelocity: 3
MinVelocity: 1
MaxRadius: 5
MinRadius: 1

For the collision detection algorithm, I use an inefficeint n^2 (n squared) algorithm to detect collisions between objects. The purpose of the assignment was to use multipull threads in a project. If I were to use a more efficient algorithim, I would be able to include many more circles in the simulation.


