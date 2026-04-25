Several of the effects used in this module use the [GreenSock Animation Platform (gsap)](https://gsap.com/) library to animate over time.  This means that they support GSAP's easing functions.

**What even is an easing function?**

An easing function is a mathematical formula that specifies the rate of change over time for a value.  Generally in the case of this module, this is a `progress` value that represents how complete the effect's animation is.

Most easing functions provided by GSAP have three variants:

- **in** The "in" variant of an easing function indicates that the function should be applied only to the first half of the animation
- **out** The "out" variant of the easing function is the opposite -- it should only be applied to the latter half
- **inOut** This version indicates that the function should be applied to both the beginning (in) and ending (out) of the animation

The following easing functions are supported:
- `none` (Linear)
- `power1`
- `power2`
- `power3`
- `power4`
- `back`
- `bounce`
- `circ`
- `elastic`
- `expo`
- `sine`

Of these, all except for `none` have `in`, `out`, and `inOut` variants.

# Easing Parameters

<img width="360" align="right" alt="image" src="https://github.com/user-attachments/assets/6af60dcb-baaa-4629-9318-a60959e9ee3c" />

Some easing functions such as `back` and `elastic` support optional parameters that are passed to the function to further customize its behavior.  These parameters are optional, and should be separated by commas.

For instance, entering `1, 0.3` into the Params field for an `elastic.out` will cause the module to pass `elastic.out(1, 0.3)` to GSAP as the easing function.

# More Information
For more information, and a handy graph visualizer of the different functions, see [GSAP's documentation](https://gsap.com/docs/v3/Eases/)