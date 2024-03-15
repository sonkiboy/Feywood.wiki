The **Screen Transition** component in Prefabs handles transition effects on screen. Actual effect is handled by the "Screen Transition" Script attached to the root object of the prefab; which exposes the following variables;

![](https://i.imgur.com/jyC0iUC.png)
- **Material:** The screen transition material.
  - Note that on scene load, a unique material instance is created off of this parameter.

The next three values affect properties within the material.
- **Smoothing:** Affects how soft the transition is, with lower numbers creating a more abrupt edge and higher numbers giving more of a fade.
- **Color:** Affects the color that the transition fades into or out of.
- **Transition Img:** Affects the transition image. This is only relevant for the `Image` and `Image_Reverse` styles.

Note that the above values are only applied to the material when `In()` and `Out()` are first called, and not during the transition's run. If requested I can make this not the case.

The next two values affect _fade in_; when the scene is initially loaded, as well as when `In()` is manually called, it takes these parameters into account. The `In()` function transitions from the Material's set color (default black) into the scene.
- **Fade In Duration:** Float. The length of the transition in seconds.
- **Fade In Style:** Enum. Chooses the style of the transition. Note that because the transition is technically playing in inverse, things such as `up_down` will play in the opposite direction of what it seems.

The next two values affect _fade out_; when `Out()` is manually called, it takes these parameters into account. The `Out` function transitions from the scene into the Material's set color (default black).
- **Fade Out Duration:** Float. The length of the transition in seconds.
- **Fade Out Style:** Enum. Chooses the style of the transition.

Both the `In()` and `Out()` functions can take a parameter called `complete`, which asks for an Action, aka [Lambda Function](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/lambda-expressions), as for what to do once the transition is completely finished. For example, the `SceneChange` script does the following:

![](https://i.imgur.com/jU8226C.png)

Another possible use for this is to chain transitions, eg. by doing `SceneTransition.Out(SceneTransition.In())`. With the right texture, this could be used for various effects such as closing and reopening one's eyes.

For setting either the `FadeInDuration` or `FadeOutDuration` variables programmically, they utilize the enum `style` within the script. 