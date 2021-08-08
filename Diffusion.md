In this chapter we will be implementing **diffusion**. Diffusion is the process that makes properties of the fluid spread to their surroundings over time.

Just like with advection, both velocity and the dye should diffuse over time. The rate of that diffusion is connected to the viscosity of the fluid we are simulating. For example, if you were to pour water on a flat surface it would quickly spread out into a thin layer. Honey, on the other hand, would take a lot longer to diffuse.

Now that we have a good idea of what diffusion is, let's take a look at the math.

## Section 1: Diffusion equations
When we imagine diffusion we think of the boundary of the fluid spreading out, but in reality every part of the fluid is mixing with everything around it. To simulate diffusion we will make every cell's value closer to the average of its neighbors.

So we might come up with these equations:

![\text{let } s^n_{i,j} = (x^n_{i+1,j} + x^n_{i-1,j} + x^n_{i,j-1} + x^n_{i,j+1}) / 4](https://latex.codecogs.com/svg.latex?\text{let&space;}&space;s^n_{i,j}&space;=&space;(x^n_{i&plus;1,j}&space;&plus;&space;x^n_{i-1,j}&space;&plus;&space;x^n_{i,j-1}&space;&plus;&space;x^n_{i,j&plus;1})&space;/&space;4)

![x^{n+1}_{i, j} = x^n_{i,j} + k * (s^n_{i,j} - x^n_{i,j})](https://latex.codecogs.com/svg.latex?x^{n&plus;1}_{i,&space;j}&space;=&space;x^n_{i,j}&space;&plus;&space;k&space;*&space;(s^n_{i,j}&space;-&space;x^n_{i,j}))

Here the coefficient *k* represents how fast the diffusion should be, and should be based on a combination of the viscosity and the time delta of the frame.


## Section 2: Stable diffusion
So that's it then, right? Well, no. If we take a closer look, the above equation uses a linear interpolation scheme that requires that *k* is between 0 and 1. But if *k* is based on the time step and viscosity, we have no guarantee of that!

Ideally we want a **stable** method of simulation. This means that our equations should work with any parameter values.

Just like with advection, it can be helpful to try it reversed. With that approach we might get

![x^{n}_{i, j} = x^{n+1}_{i,j} - k * (s^{n+1}_{i,j} - x^{n+1}_{i,j})](https://latex.codecogs.com/svg.latex?x^{n}_{i,&space;j}&space;=&space;x^{n&plus;1}_{i,j}&space;-&space;k&space;*&space;(s^{n&plus;1}_{i,j}&space;-&space;x^{n&plus;1}_{i,j}))

Note that these two versions are not equivalent, but both represent a similar concept where a cell gets closer to the average of its neighbors over time.

Solving the above equation for the next step's value we get

![x^{n+1}_{i, j} = \frac{x^{n}_{i,j} + k * s^{n+1}_{i,j}}{1 + k}](https://latex.codecogs.com/svg.latex?x^{n&plus;1}_{i,&space;j}&space;=&space;\frac{x^{n}_{i,j}&space;&plus;&space;k&space;*&space;s^{n&plus;1}_{i,j}}{1&space;&plus;&space;k})

This equation works for any (positive) value of *k* which is exactly what we needed! (If you're still not sure how we got here, go back and watch [Inspecto's video explanation](https://youtu.be/qsYE1wMEMPA?t=292).)


## Section 3: Jacobi iteration
But wait... this new equation uses the neighbor's *next* values to calculate our next value. So how does that work?

Well, since all the next-step values are co-dependent, what we've really created is a huge system of equations. Luckily we can use a very simple algorithm to solve this system iteratively. That algorithm? **Jacobi iteration**.

We'll quickly note here that Inspecto's video uses the term **Gauss-Seidel iteration** instead. You can read about the difference [here](https://www.sciencedirect.com/topics/engineering/gauss-seidel-method), but with our GPU-based approach we have to use the less-accurate Jacobi iteration.

So how does this algorithm work? Basically we set our initial guess for each next-step value to the previous value. We then use our equation to update our texture of guesses and repeat that process many times to increase accuracy. For diffusion, a good number of iterations is 20, but you can choose any value you like.


## Section 4: Generalization
As mentioned above, Jacobi iteration is a general technique for solving systems of equations. We will actually need to use it again for projection, so it will be useful to generalize our shader. For both diffusion and projection it is possible to distill our equation to

![x^{n+1}_{i, j} = \frac{\alpha * y^{n}_{i,j} + 4 * s^{n+1}_{i,j}}{\beta}](https://latex.codecogs.com/svg.latex?x^{n&plus;1}_{i,&space;j}&space;=&space;\frac{\alpha&space;*&space;y^{n}_{i,j}&space;&plus;&space;4&space;*&space;s^{n&plus;1}_{i,j}}{\beta})

Here *s* is defined the same way as above, *y* is a texture (same or different from *x*), and *alpha* and *beta* are constants.

We can rearrange our diffusion equation from above to put it into this form. If we do so we get that *y* is the same as *x*, *alpha* is 4/*k*, and *beta* is 4/*k* \* (1 + *k*).

After implementing diffusion we get an output like this

![Diffusion GIF](images/diffusion.gif)

The above example used a diffusion strength of 10.


## Section 5: Implementation hints
Since Jacobi iteration is used in both diffusion and projection, we recommend making a shader at `glsl/jacobi.glsl` for this chapter. At this point you know enough to implement it yourself, but we're including a few extra hints in case you need some help.

1. Your shader uniforms should look like this
    ```glsl
    uniform sampler2D x;
    uniform sampler2D y;
    uniform float alpha;
    uniform float beta;
    uniform vec2 res;
    ```

2. For jacobi iteration our loop needs to be in JavaScript, not GLSL. This is because we need to update the whole texture of guesses before making new guesses.

3. In order to keep your JavaScript wrapper function adaptable it is best to keep your iterateration loop in `update` rather than doing it from within the function. This is because we can't swap `this.outputTexture` and our `x` texture from inside `jacobi`. Another option here is to create a texture `this.jacobiTexture` which is only used from within the `jacobi` function.


Now that our velocities are able to move and spread over time, we need to start enforcing our **boundary conditions**. That will be the focus of our [[next chapter|Boundary-Conditions]]. 

Now is also a great time to check out [[Appendix A: Beautifying Your Render|Beautifying-Your-Render]] which shows you how to make your render shader produce a more visually appealing output.