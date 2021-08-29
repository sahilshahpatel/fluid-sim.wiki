You're almost done! This is the last main series chapter. In this chapter we will be implementing **vorticity confinement**.

Our previous techniques for advection, diffusion, and projection are great because they are *stable*, which means that no matter the time step they will get a reasonable result. However, these methods do have downsides. One important downside is that they reduce the *vorticity* (think whirlpools or swirls) of our fluid. We can combat this to some extent by adding a restoring force.


## Section 1: The Math