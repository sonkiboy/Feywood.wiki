The **Screen Transition** component in Prefabs handles transition effects on screen. Actual effect is handled by the "Screen Transition" Script; which exposes the following variables;

![](https://i.imgur.com/zIUULMv.png)
- **Material:** The screen transition material. Leave alone.
- **Smoothing:** Affects how soft the transition is, with lower numbers creating a more abrupt edge and higher numbers giving more of a fade.

The next two values affect _fade in_; when the scene is initially loaded, as well as when `In()` is manually called, it takes these parameters into account. The `In()` function transitions from the Material's set color (default black) into the scene.
- **Fade In Duration:** Float. The length of the transition in seconds.
- **Fade In Style:** Enum. Chooses the style of the transition. Note that because the transition is technically playing in inverse, things such as `up_down` will play in the opposite direction of what it seems.

The next two values affect _fade out_; when `Out()` is manually called, it takes these parameters into account. The `Out` function transitions from the scene into the Material's set color (default black).
- **Fade In Duration:** Float. The length of the transition in seconds.
- **Fade In Style:** Enum. Chooses the style of the transition.

Both the `In()` and `Out()` functions can take a parameter called `complete`, which asks for an Action, aka [Lambda Function](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/lambda-expressions), as for what to do once the transition is completely finished. For example, the `SceneChange` script does the following:

![](https://i.imgur.com/jU8226C.png)