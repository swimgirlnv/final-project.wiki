# Goal: Interactivity + More Animations for Fish, Tank Environment

<img width="1422" height="825" alt="Screenshot 2025-12-01 at 8 37 15 PM" src="https://github.com/user-attachments/assets/3eeeee90-2730-4827-83da-1a7bc182e437" />

- Updated the UI so the menus are now icons that open as drawers on the left.
- Tank now has glass walls and "water" on top
- Fish is shaded and sliders to adjust the body are improved.

Accomplished some of the goals from last week:
- ✔️ Add noise function to map where plants appear in the tank.
- ✖️ Ensure plants don't drift outside of the tank "wall"
- ✖️ Ensure elements in tank don't intersect with each other (realism!)
- ✔️ Add fish house element and update simple sand floor to be a sand -> gravel slider.

Becca is not sure how to really do the intersection code, but provided a hacky way to ensure plants don't drift outside the glass by moving their spawn locations!

# Milestone 2: Implementation part 2 (due 11/24)

## Becca's Reflection:

> Completed core plant layers
> - Egeria, barclaya, and multiple coral types (fan + staghorn + reef) are now fully hooked up with UI:
> - Sliders for count, radius / size, branching, and node counts.
> - All use the shared collision grid to (technically) avoid overlapping each other and the decorations. Still WIP.
> - A “scatter” and “regenerate everything” workflow so the whole tank can be re-rolled with one click.

> Richer decorations
> - Driftwood: gnarl, twist, detail, grain frequency, and warm/cool controls.
> - Boulder fields with adjustable count and regeneration.
> - A pineapple "fish house" decoration with stack height, radius, and leafy growth on top.

> Treasure chest:
> - Random placement via collision system.
> - Sliders for treasure amount, rotation, bubble count.

> Bubbles + chest interaction
> - A bubble particle layer that spawns from the chest and from user interactions.
> - Clicking the tank floor in interaction mode spawns “puffs” of bubbles.

> Critter prototypes
> - Hermit crab with a multi-sphere shell and body/leg breakdown (body/head, legs+claws, shell) for shading.

> What I had to cut (and why)
> - True volumetric caustics / god-rays. I experimented with more complex water caustic effects, but couldn't get it looking good. I kept a simpler lighting model for now.
