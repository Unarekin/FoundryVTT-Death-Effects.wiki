Writing macros for Death Effects is fairly simple, actually.  Death Effects adds some extra functionality directly to Token objects to facilitate this:

# Examples

```js
// This snippet will play the pre-configured
// death effects for the currently selected token.
const token = canvas.tokens.controlled[0];
if (!token) throw new Error("No token selected");
await token.playDeathEffects();
```

```js
// This snippet will play a set of death effects
// based on a provided configuration, overriding
// whatever might be configured on the selected token
const animationConfig = {
  "version": "1.0.0",
  "enabled": true,
  "autoHide": false,
  "effects": [
    {
      "id": "99oNXruajauAGwaQ",
      "version": "1.0.0",
      "label": "",
      "type": "tint",
      "start": 0,
      "tint": "red",
      "replace": false
    },
    {
      "id": "lRF6iaOb8020WRR0",
      "version": "1.0.0",
      "label": "",
      "type": "dissolve",
      "start": 500,
      "duration": 1000,
      "easing": "none",
      "easingParams": "",
      "blockSize": 1
    }
  ]
}

const token = canvas.tokens.controlled[0];
if (!token) throw new Error("No token selected");
await token.playDeathEffects(animationConfig);

```