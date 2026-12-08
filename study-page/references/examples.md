# Examples

Excerpts from two real study pages for an OpenGL course: A2 (a 2D tangram drawn with one VAO) and A3 (the same figure as 3D meshes, with a scene graph, an orbit camera and an animation between two layouts). They show the register to hit. Copy the reasoning, not the wording or the structure.

## A walkthrough step

`pickagram.cpp`, heading **Pose and Piece::update**:

> - **Pose** = position (vec3) + orientation (quaternion).
> - `glm::mix`: linear interpolation, `a + (b−a)·t`, so the pivot moves in a straight line.
> - `glm::slerp`: spherical interpolation. It rotates around one fixed axis at constant angular speed from one orientation to the other, along the shortest arc. Interpolating matrices or Euler angles element-wise would distort the piece or take odd paths.
> - Model = **T · R**, no S: the meshes are already real size.

Each term is defined in one sentence where the trace first reaches it, the alternative is named with the reason it fails, and the missing S is explained, since an examiner who knows A2 will ask about it.

A weak version of the same step: "This function smoothly moves each piece from one position to another using interpolation." It names nothing the reader could repeat in an exam.

## A magic number

> `UNIT = 0.316` converts grid units to clip space: the rabbit is about 5 units tall, clip space is 2 tall, 5 × 0.316 ≈ 1.6 fits with a margin. `ORIGIN` shifts the whole rabbit to centre it.

The unit (grid units in, clip space out), the arithmetic behind the value and the reason for the leftover margin. When a value was tuned by eye, the page says that instead of inventing a derivation.

## A requirement card

From "The statement, line by line". The quote is verbatim from the assignment PDF, with the marked phrases highlighted; the code snippets come from the source with their real line numbers.

> **Statement:** "To move the surface, press and hold down the left mouse button while dragging the mouse. […] If you drag the mouse upwards, the surface (and all above) should move in the direction of the ==front vector of the camera, away from the camera==."
>
> **Code:** `MyApp::cursorCallback`, shown with its line numbers.
>
> **Why it meets it:**
> - dx > 0 (right) adds `right()`, dx < 0 subtracts it: the left-side vector.
> - Screen y grows downward, so dragging up gives dy < 0 and `−front()·dy` moves along `front()`, away from the camera.
> - `right()` and `front()` come from the active camera's quaternion, so this works from any view.
>
> **Jump to:** Mouse: drag the table · right / front: camera axes

When the code chose a different route than the one the statement recommends, the card says so and quotes the sentence that allows it: "the figure stands in XY and the box in ZY, not the recommended XZ; the statement allows 'any 2 clearly distinct planes'."

## A likely question

> **Why slerp and not lerp for rotations?**
> Lerping quaternions component-wise leaves the unit sphere (needs normalizing) and the angular speed is not constant. Slerp follows the great arc between them: one fixed axis, constant speed, shortest path. Positions are plain vectors, so lerp (`glm::mix`) is right for them.

The summary is the question as the examiner would phrase it. The answer gives the mechanism and closes the obvious follow-up (then why lerp for positions?).

## A live change

> **Wrong matrix order ⚠️**
> In `Piece::update`. Now the rotation also turns the translation vector around the origin, so the pieces leave their places.
> `glm::mat4_cast(rotation) * glm::translate(IDENTITY, position)`
> *(screenshot of the built and run result)*

Where the edit goes, the exact line, the mechanism behind what you see, and the proof. ⚠️ marks the drills that break the scene, the ones an examiner uses to test understanding.

## Two pages, two section lists

- **A2**, a first assignment with one file and fixed geometry: hero, walkthrough, a scroll-driven transform-order demo, likely questions, live changes, self test, the statement.
- **A3**, a sequel with far more moving parts: hero driven by the real animation, a "what changed since A2" table, the statement, walkthrough, a numeric trace of one vertex from OBJ file to pixel, a side-view projection diagram, a playground with break-it toggles (depth test, culling, wireframe, matrix order), likely questions, live changes, self test.

A3 gained the trace and the projection diagram because P·V·M with a quaternion camera is where A3 students get lost; A2 had no camera, so neither would have earned a place there.
