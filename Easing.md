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

# Easing Graphs

<table>
  <tr>
    <th>power1.in</th>
    <th>power1.out</th>
    <th>power1.inOut</th>
  </tr>
  <tr>
    <td><img width="300" alt="image" src="https://github.com/user-attachments/assets/8039038f-bd7e-4996-a952-ec3170bfb49a" /></td>
    <td><img width="300" alt="image" src="https://github.com/user-attachments/assets/1f2abd5f-4afe-4fbd-a376-906a9a3069b6" /></td>
    <td><img width="300" alt="image" src="https://github.com/user-attachments/assets/250a54a6-90ca-4363-a8f5-ef0bee81044b" /></td>
  </tr>
  <tr>
    <th>power2.in</th>
    <th>power2.out</th>
    <th>power2.inOut</th>
  </tr>
  <tr>
    <td><img width="300" alt="image" src="https://github.com/user-attachments/assets/eb3c159c-552e-4bbb-ab05-886a7c1f08a9" /></td>
    <td><img width="300" alt="image" src="https://github.com/user-attachments/assets/788305a1-cf73-44ce-b7e5-9248cdcae827" /></td>
    <td><img width="300" alt="image" src="https://github.com/user-attachments/assets/ff034416-d05a-451c-9804-b4d71c9c3fcb" /></td>
  </tr>
  <tr>
    <th>power3.in</th>
    <th>power3.out</th>
    <th>power3.inOut</th>
  </tr>
  <tr>
    <td><img width="300" alt="image" src="https://github.com/user-attachments/assets/86f120cd-e0c7-445c-8bd9-f44aed164ab2" /></td>
    <td><img width="300" alt="image" src="https://github.com/user-attachments/assets/faa1f805-e0b6-4e09-8d04-70b51ea10473" /></td>
    <td><img width="300" alt="image" src="https://github.com/user-attachments/assets/8aa3003d-15d7-4351-a00d-caa2ad8b549b" /></td>
  </tr>
  <tr>
    <th>power4.in</th>
    <th>power4.out</th>
    <th>power4.inOut</th>
  </tr>
  <tr>
    <td><img width="300" alt="image" src="https://github.com/user-attachments/assets/ab5061da-c93f-4771-af3c-70cf8e22d67a" /></td>
    <td><img width="300" alt="image" src="https://github.com/user-attachments/assets/36578629-0621-47be-962e-aaba70bdfe87" /></td>
    <td><img width="300" alt="image" src="https://github.com/user-attachments/assets/557f1851-7e1f-4415-a3ee-79ade1e045d5" /></td>
  </tr>
  <tr>
    <th>back.in</th>
    <th>back.out</th>
    <th>back.inOut</th>
  </tr>
  <tr>
    <td><img width="300" alt="image" src="https://github.com/user-attachments/assets/23c6fc64-70c3-4990-8ae8-2434c68c1d3f" /></td>
    <td><img width="300" alt="image" src="https://github.com/user-attachments/assets/b4b114c3-ec08-4e70-a5de-315130f6b62a" /></td>
    <td><img width="300" alt="image" src="https://github.com/user-attachments/assets/a25998d1-d648-4cb1-b79c-bd828c78ec40" /></td>
  </tr>
  <tr>
    <th>bounce.in</th>
    <th>bounce.out</th>
    <th>bounce.inOut</th>
  </tr>
  <tr>
    <td><img width="300" alt="image" src="https://github.com/user-attachments/assets/64da4df8-b919-4fed-8838-aeed82bebca2" /></td>
    <td><img width="300" alt="image" src="https://github.com/user-attachments/assets/d3549326-ba11-4ebf-8dbe-013c95cfb2eb" /></td>
    <td><img width="300" alt="image" src="https://github.com/user-attachments/assets/f1ce2a1d-06ff-4d7c-9b5d-02295994d7aa" /></td>
  </tr>
  <tr>
    <th>circ.in</th>
    <th>circ.out</th>
    <th>circ.inOut</th>
  </tr>
  <tr>
    <td><img width="300" alt="image" src="https://github.com/user-attachments/assets/4694c7f8-226e-43a9-9eaa-87f1c523b50d" /></td>
    <td><img width="300" alt="image" src="https://github.com/user-attachments/assets/18439272-d8d3-4f61-865d-23a9c5a74d46" /></td>
    <td><img width="300" alt="image" src="https://github.com/user-attachments/assets/084742be-1975-4af0-a01b-dfad39341942" /></td>
  </tr>
  <tr>
    <th>elastic.in</th>
    <th>elastic.out</th>
    <th>elastic.inOut</th>
  </tr>
  <tr>
    <td><img width="300" alt="image" src="https://github.com/user-attachments/assets/379ab7c2-2949-4bc7-95a9-9813dd6d3eee" /></td>
    <td><img width="300" alt="image" src="https://github.com/user-attachments/assets/6905c8eb-026f-4765-8ac3-612061b370ff" /></td>
    <td><img width="300" alt="image" src="https://github.com/user-attachments/assets/9c4b7d60-af97-4a90-a945-7e018ae377fb" /></td>
  </tr>
  <tr>
    <th>expo.in</th>
    <th>expo.out</th>
    <th>expo.inOut</th>
  </tr>
  <tr>
    <td><img width="300" alt="image" src="https://github.com/user-attachments/assets/d1523f2f-a9ee-440f-a1e0-cab28356589b" /></td>
    <td><img width="300" alt="image" src="https://github.com/user-attachments/assets/95ae0bab-3eb7-443f-b616-92403b1526fb" /></td>
    <td><img width="300" alt="image" src="https://github.com/user-attachments/assets/4800664b-64c5-4781-b48c-b49c93b84a74" /></td>
  </tr>
  <tr>
    <th>sine.in</th>
    <th>sine.out</th>
    <th>sine.inOut</th>
  </tr>
  <tr>
    <td><img width="300" alt="image" src="https://github.com/user-attachments/assets/38b2342f-d448-4f9f-9eca-e69f253a4c73" /></td>
    <td><img width="300" alt="image" src="https://github.com/user-attachments/assets/ce6e84ff-126a-46bf-a614-59c590a3fb5a" /></td>
    <td><img width="300" alt="image" src="https://github.com/user-attachments/assets/6d213802-2082-42f2-a526-b7eae040969c" /></td>
  </tr>
</table>


# Easing Parameters

<img width="360" align="right" alt="image" src="https://github.com/user-attachments/assets/6af60dcb-baaa-4629-9318-a60959e9ee3c" />

Some easing functions such as `back` and `elastic` support optional parameters that are passed to the function to further customize its behavior.  These parameters are optional, and should be separated by commas.

For instance, entering `1, 0.3` into the Params field for an `elastic.out` will cause the module to pass `elastic.out(1, 0.3)` to GSAP as the easing function.

# More Information
For more information, and a handy graph visualizer of the different functions, see [GSAP's documentation](https://gsap.com/docs/v3/Eases/)