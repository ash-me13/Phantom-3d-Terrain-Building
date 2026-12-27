# 🌍 3D Terrain Gerenation

Ever wondered what it would it would be like to create your own little world?

That's pretty much what I wanted to try with **3D Terrain Generation.**

It's a browser-based 3D world generator made using JavaScript and Three.js. You can generate different landscapes with mountains, valleys, lakes, forests and even snowy peaks. Every world is generated automatically, so you don't have to build the terrain yourself. 

And yes, you can change the seed and get a completely different world!

## Preview of the project

![Demo of 3D Terrain](https://github.com/ash-me13/Phantom-3d-Terrain-Building/blob/main/src/assets/preview.gif)

## ✨ Things you can play around with 

- **🏔️Terrain generation** - Creates mountains, valleys and other landscape features using Simplex Noise. 

- **🎲 World seeds** - Want to revisit a world you generated earlier? Just use the same seed. 

- **🎨 Terrain colours** - Different heights get different colours, from grass and sand to rocks and snow. 

- **🎨 Terrain colours** - Water is added to lower parts of the terrain to create lakes. 

- **🌲 Forests** - Trees are placed across suitable areas. The generator can currently handle up to. 500 trees. 

- **☀️ Lighting & atmosphere** - Sunlight, shadows, fog and sky help bring the world to life. 

- **🎮 Camera controls** - Move around, zoom in, zoom out and look at your world from different angles. 

- **⚙️ World settings** - Change the seed, mountain height, sunlight intensity or switch to wireframe mode. 

- **🧹 Memory cleanup** - old terrain geometries and materials are disposed of when a new world is generated. 

## 🛠️ What's under the hood?

Here's what I useed to build 3D Terrain Generation:

- HTML & CSS

- JavaScript

- Three.js

- Simplex Noise

- Alea (for seeded randomness)

- Vite

- Git

## 🧠 A little about how it works

so, how does 3D Terrain Generation actually create a landscape?

It starts with a simple plane divided into lots of smaller sections. Then, Simplex Noise is used to change the height of individual vertices. 

By Combining multiple layers of noise, the terrain gets its mountains, valleys and uneven surfaces instead of looking like a completely flat surface. 

After that, colours are assigned depending on elevation. Lower areas can become sandy, higher areas rocky, and the tallest peaks get snow. 

Water is added to cover the lower parts of the landscape, and trees are placed wherever the terrain is suitable. 

One thing I also worked on was using **Instanced Meshes** for the trees. This helps keep things running smoothly without treating every single trees as a seprate draw call. 


And that's basically how a world comes together!

## 🚧 What's the current status?

The main terrain generation and 3D environment are working. 

I'm currently working on the regenration controls and testing how everything behaves when different settings are changed. 

There's still plenty of room for improvement, but that's part of the fun!

## 👩‍💻 Developer: Ujala Gupta
Made with ☕, curiosity and probably a few bugs. 