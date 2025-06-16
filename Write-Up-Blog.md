# Initial State - EON-1 Orbital Mission

## Introduction
Last weekend, I spent the entire day vibe-coding with the new Amazon Q CLI after hearing about the [Build Games with Amazon Q CLI](https://community.aws/content/2xIoduO0xhkhUApQpVUIqBFGmAc) campaign during the recent AWS Malaysia User Group event. The campaign is all about getting hands-on experience with an AI coding assistant and letting your creativity and imagination bring a new game to life using Amazon Q CLI.

Normally, my primary coding co-pilot is ChatGPT, but for this project, I decided to stick with Amazon Q CLI as my main AI programming partner.

The game I chose to build is inspired by orbital dynamics, a topic I studied during my Physics degree. I named it Initial State – EON-1 Orbital Mission. In this game, players are tasked with launching the EON-1 space colony into a stable orbit around a new host star. With no propulsion after launch, the only force at your disposal is gravity.You set the initial velocity with a single mouse drag (which is where the name _Initial State_ comes from) — from that moment on, it is all physics. Survive 10 in-game years without crashing into the star or drifting into deep space, and you win.

## Quick Setup

I followed the setup steps outlined in the official [community post](https://community.aws/content/2ulGwNwLFj5grS8hXJBMCN78Qwl), which are easy to follow for anyone getting started. Since I developed the game inside my WSL2 environment on Windows, I used the Ubuntu installation guide for Amazon Q CLI.

To begin, you will need an [Amazon Builder ID](https://community.aws/builderid?trk=b085178b-f0cb-447b-b32d-bd0641720467&sc_channel=el), which is required to authenticate and use the CLI.

![Amazon Builder ID page](https://github.com/user-attachments/assets/17729fbe-178a-49f9-8890-0aa82e218768)

*Figure: The interface shown when you first launch Amazon Q CLI.*

## Start Small — Build Iteratively
One of the most effective strategies I learned was to start small and build iteratively.

When prompting the AI, do not immediately ask for an entire end-to-end solution. Instead, begin with a simple, focused request — such as scaffolding a single feature. Use the AI to help you lay the foundation, and once that part is working, build on it step by step.

If you go all-in with a big prompt expecting a complete, working solution, be prepared for unexpected bugs and the mental load of debugging something you didn not fully write yourself. That is where we often heard: “AI writes the code in 5 minutes, but you spend 5 hours debugging it.”

So, treat the AI like a programming partner. Verify each step, build incrementally, and remember: it’s not replacing you — it is building with you.

## Outline First — Be Specific with Your Needs
Before writing any code, I started by outlining everything I wanted the game to have. Just like in any good prompt engineering approach, specificity matters. Describe what you are building, the expected features, gameplay mechanics, and even how interactions should feel.

Here is an example of the initial prompt I gave to Amazon Q CLI:

Initial Prompt:
````
## Game Title:  Initial State - EON-1 Orbital Mission

### Game Background

In a distant future, Earth has become uninhabitable. You are the orbital engineer in charge of launching a space station colony called EON-1 into a stable orbit around a new host star. With limited fuel and no engines after launch, your only tool is the gravitational pull of the sun. The survival of your people depends entirely on whether you can place the colony in a safe and stable orbit.

This simulation is inspired by the N-body problem, but simplified to a single sun and one orbiting satellite for clarity and playability.

### Game Objective

Launch the space colony EON-1 into orbit using a single mouse drag to set its initial velocity. Once released, the only force acting on it is gravity from the central star. Your goal is to survive in a stable orbit for 10 in-game years without crashing into the star or drifting off into space.

### Mechanics

**Launch Phase:**

* Left-click on screen to place the colony.
* Click and drag to define the launch vector.

* The direction and length of the drag determine initial velocity.
* Release the mouse to launch.

**Simulation Phase:**

* A gravitational force pulls the colony toward the center star.
* The object moves according to Newtonian physics (massive sun, small satellite).
* The orbit path is visualized using a trailing line.

**Game Rules:**

* If the colony crashes into the sun: game over.
* If the colony escapes the gravitational field (off screen): game over.
* If the colony survives for 10 years in orbit: player wins.

### Features to Implement

1. A central star with a fixed position and high mass.
2. A single orbiting body (the colony) affected by gravitational force.
3. A simple physics engine:

   * Gravitational force: F = G \* m1 \* m2 / r^2
   * Acceleration: a = F / m
   * Velocity and position update via time steps.
4. Launch mechanics using mouse input (click-drag-release).
5. Real-time display of:

   * Orbital time (years survived)
   * Distance from the star
   * Stability score
6. Trail rendering for visualizing the orbit path.
7. Win/lose conditions with reset option.

### Enhancements

* A temperature indicator: too close or too far reduces orbit stability.
* A stability meter: penalize eccentric orbits, reward near-circular orbits.

### Development Constraints

* Use Python and Pygame only.
* Physics calculations should remain simple and clear.

````
A great feature of Amazon Q CLI is the `\editor` command, which allows you to write long, detailed prompts directly in your default text editor. This is especially useful when you're working on multi-step instructions or want to structure your prompt clearly without being limited by the terminal.

![Amazon Q CLI editor prompt](https://github.com/user-attachments/assets/06ee3457-e76b-4792-9763-96d5dbd40946)

*Figure: Writing prompts directly in your default editor using the `\editor` command. After saving and closing the editor, your prompt is automatically sent to the model.*

By clearly stating the core idea, constraints, and goals, the AI gave me a scaffold that was surprisingly close to what I envisioned. It handled physics setup, basic Pygame window management, and even the core logics saving me hours of boilerplate setup.

## AI-Generated Orbital Physics

One of the most interesting things I see while working with Amazon Q CLI is its ability to translate Newtonian gravity — a fundamental physics concept — into functional, playable game logic.

### Physics Used

The simulation uses Newton's Law of Universal Gravitation:

$F = G \cdot \frac{m_1 \cdot m_2}{r^2}$

Acceleration is then calculated and broken into components:

$a_x = a \cdot \cos(\theta), \quad a_y = a \cdot \sin(\theta)$

These values are used to update velocity and position:

$v = v + a \cdot \Delta t, \quad x = x + v \cdot \Delta t$

### Code Snippet

```python
r = math.hypot(dx, dy) * SCALE
force = G * self.mass * star.mass / (r * r) * GRAVITY_MULTIPLIER
angle = math.atan2(dy, dx)
ax = force * math.cos(angle) / self.mass
ay = force * math.sin(angle) / self.mass
self.vel = (self.vel[0] + ax * dt / SCALE, self.vel[1] + ay * dt / SCALE)
self.pos = (self.pos[0] + self.vel[0] * dt / SCALE, self.pos[1] + self.vel[1] * dt / SCALE)
```

This is a concept taught in entry-level physics, and it is really fascinating to see how an AI can implement it correctly. Beyond just vibe-coding, this project became an unexpected refresher on the physics I studied during my university years.

## Final Gameplay and Debugging Process

After running the generated code, the game launched successfully. However, as expected, there were a few bugs such as some buttons did not respond, and certain UI elements were not functioning as intended.

To resolve this, I documented all the issues and wrote a clear list of fixes in the `\editor` feature of Amazon Q CLI. Then, I passed this prompt back to the AI to generate the corrected code.

![feedback](https://github.com/user-attachments/assets/81e4cdef-d3fe-4eb5-8d3f-dd831c11a468)

*Figure: Listing feedback and issues found after the initial run.*

![response](https://github.com/user-attachments/assets/b44e7dba-d8f8-4774-adad-21438e217665)

*Figure: AI-generated improvements and fixes suggested by Amazon Q CLI.*

After applying the improvements, the game finally worked as expected!

## Final Screenshots

![game1\_sc](https://github.com/user-attachments/assets/d2f08a83-6f78-4413-85e6-b7173ae5ce20)

*Figure: Main menu of Initial State.*

![game3](https://github.com/user-attachments/assets/539bf0e4-3133-4ce5-9ffd-aba7b55f4e88)

*Figure: The player must launch the colony into a stable orbit using only gravity.*

![game2\_failed](https://github.com/user-attachments/assets/e7a4010e-03fa-4287-9e34-9b25394f63f6)

*Figure: If the orbit is unstable or too slow, the colony crashes into the star and the mission fails.*

![game4](https://github.com/user-attachments/assets/4b08c711-6e6b-427f-8426-03376e2e5df3)

*Figure: Survive 10 in-game years in stable orbit and you win the mission.*

## Conclusion

This project was a great example of how AI can support creative coding through fast, iterative development. My workflow followed a simple cycle:

1. **Start with a clear idea** – Define the core gameplay and mechanics in a prompt.
2. **Generate base code** – Use Amazon Q CLI to scaffold the game.
3. **Test and observe** – Run the game, spot any bugs or missing logic.
4. **Describe fixes clearly** – Use the `\editor` to give structured feedback to the AI.
5. **Regenerate and refine** – Apply the AI’s updated code and continue improving.

This vibe-coding loop helped me stay focused on design and gameplay, while letting the AI handle much of the boilerplate and iteration. In the end, I shipped a working game prototype faster than I could have with manual workflow.

