# Project Title: Flappy

![Short Description of Image](link-to-your-screenshot-or-gif.gif)

## 🎮 Overview
A simple 2D reconstruction of the classic *Flappy Bird* mobile game

## 🛠 Tech Stack
* **Unity Version:** Unity 6 (6000.2.8f1)
* **Language:** C#

## 🚀 Key Technical Features
1. **Physics based Gameplay:**
   - `Rigidbody2D` for the "weight" of the bird
   - `Circle Collider 2D` for the bird to be able to "collide" into the pipe
   - `linearVelocity`  for the "flap" mechanic of the bird
2. **Pipe and its movement:**
   - `Box Collider 2D` for the pipe to be able to "block" the bird 
   - `Time.deltaTime` to ensure the movement speed will not be affected by frame rate
   - Converted into a `Prefabricated GameObject`
4. **Infinite Pipe:**
   - `Instiantiate` to spawn in new prefab
   - added a self determined timer so that the pipe do not spawn at every frame
5. **Score System:**
   -

## 📦 Third-Party Assets Used
* [Game Maker's Toolkit](https://youtu.be/XtQMytORBmM?si=eAd8V47sDjD1NXL_) - Used for tutorial and assests.
