Unityinput takes a single argument for its constructor, with all configuration parameters.

example showing all options:
```javascript
let input = new Input({
  keyboardMapping: {
    left: 37,
    right: 39,
    space: 32
  },
  mouseMapping: {
    left: 0,
    middle: 1,
    right: 2
  },
  gamepadMapping: {
    //xbox style
    a: 0,
    b: 1,
  },
  axes: {
    horizontal: [
      {
        type: "keyboard",
        positive: "right",
        negative: "left"
      },
      { type: "gamepad", axis: 0 }
    ],
  },
  buttons: {
    jump: [
      { type: "gamepad", button: "a" },
      { type: "keyboard", key: "space" }
    ]
  }
})

```