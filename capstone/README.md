# Capstone

**Live Demo**: https://alexanderslipp.github.io/cos452-AlexanderSlipp/capstone/

## Proposal
A tiny interactive toy build from a lit and textured cube. It is a dice you can roll.

## The Scene
A cube with a six-sided die texture. There is a wooden table beneath it.

## Techniques Used
Primarily uses techniques from weeks 9-12 and 6-8. The project uses week 12 as a base which utilizes a lot of concepts from earlier weeks (canvas setup, buffers, and shaders). Used week 12 mostly for interaction and delta-time. This project also uses week 9 heavily for textures. It also relies on weeks 10 and 11 for lighting. Weeks 6-8 were also used for their perspective techniques.

## Controls
**Space**: When the die is resting on the table you can press space to "roll" the die, causing it to jump, rotate in air, and land on a random face.

**Left and Right Arrows**: You can use left and right arrows to rotate the die along its vertical axis.

## Improvements
- Implement a more realistic settling mechanism: replace the current behavior of snapping to the nearest face with a real bounce and tumble on the table
- Add more dice of different shapes (d4, d6, d8, d10, d12, d20)
- Allow the user to throw the dice by clicking and dragging
- Add a shadow on the table

## Credits
Used dice texture from https://devblogs.microsoft.com/cppblog/developing-an-app-with-the-visual-studio-3d-starter-kit-part-1-of-3/

Used table texture from https://www.filterforge.com/filters/5936-diffuse.html