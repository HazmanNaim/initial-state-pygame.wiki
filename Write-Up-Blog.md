# Initial State - EON-1 Orbital Mission

## Introduction
Last weekend, I spent the entire day vibe-coding with the new Amazon Q CLI after hearing about the [Build Games with Amazon Q CLI](https://community.aws/content/2xIoduO0xhkhUApQpVUIqBFGmAc) campaign during the recent AWS Malaysia User Group event. The campaign is all about getting hands-on experience with an AI coding assistant and letting your creativity and imagination bring a new game to life using Amazon Q CLI.

Normally, my primary coding co-pilot is ChatGPT, but for this project, I decided to stick with Amazon Q CLI as my main AI programming partner.

The game I chose to build is inspired by orbital dynamics, a topic I studied during my Physics degree. I named it Initial State – EON-1 Orbital Mission. In this game, players are tasked with launching the EON-1 space colony into a stable orbit around a new host star. With no propulsion after launch, the only force at your disposal is gravity.You set the initial velocity with a single mouse drag (which is where the name _Initial State_ comes from) — from that moment on, it is all physics. Survive 10 in-game years without crashing into the star or drifting into deep space, and you win.

## Quick Setup
I followed the steps outlined in the community post, which anyone can follow along with. I developed the game inside my WSL2 environment on Windows, so I followed the instructions for installing Amazon Q CLI on Ubuntu.

To get started, you will also need an [Amazon Builder ID](https://community.aws/builderid?trk=b085178b-f0cb-447b-b32d-bd0641720467&sc_channel=el), which is required to use the CLI.

Community Post: https://community.aws/content/2ulGwNwLFj5grS8hXJBMCN78Qwl

## Start Small — Build Iteratively
One of the most effective strategies I learned was to start small and build iteratively.

When prompting the AI, do not immediately ask for an entire end-to-end solution. Instead, begin with a simple, focused request — such as scaffolding a single feature. Use the AI to help you lay the foundation, and once that part is working, build on it step by step.

If you go all-in with a big prompt expecting a complete, working solution, be prepared for unexpected bugs and the mental load of debugging something you didn not fully write yourself. That is where the saying rings true: “AI writes the code in 5 minutes, but you spend 5 hours debugging it.”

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
A great thing about Amazon Q CLI is that it includes a `\editor` feature, which lets you write long prompts in your text editor.

By clearly stating the core idea, constraints, and goals, the AI gave me a scaffold that was surprisingly close to what I envisioned. It handled physics setup, basic Pygame window management, and even the core logics saving me hours of boilerplate setup.
