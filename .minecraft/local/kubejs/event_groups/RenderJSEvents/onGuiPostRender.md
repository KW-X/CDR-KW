# RenderJSEvents.onGuiPostRender

## Basic info

- Valid script types: [CLIENT]

- Has result? ✘

- Event class: RenderJSRenderGuiEvent (third-party)

### Available fields:

| Name | Type | Static? |
| ---- | ---- | ------- |

Note: Even if no fields are listed above, some methods are still available as fields through *beans*.

### Available methods:

| Name | Parameters | Return type | Static? |
| ---- | ---------- | ----------- | ------- |
| getGuiGraphics |  |  | GuiGraphics | ✘ |
| getPoseStack |  |  | PoseStack | ✘ |
| fill | int, int, int, int, int |  | void | ✘ |
| fill | int, int, int, int, int, int, int, int |  | void | ✘ |
| drawString | Component, int, int, int, int, int, int |  | void | ✘ |
| drawString | Component, int, int, int |  | void | ✘ |
| vLine | PoseStack, int, int, int, int |  | void | ✘ |
| vLine | int, int, int, int, int, int, int |  | void | ✘ |
| hLine | int, int, int, int |  | void | ✘ |
| hLine | int, int, int, int, int, int, int |  | void | ✘ |
| renderGuiItem | ItemStack, int, int |  | void | ✘ |
| drawShadowString | Component, int, int, int, int, int, int |  | void | ✘ |
| drawShadowString | Component, int, int, int |  | void | ✘ |
| drawTexture | ResourceLocation, int, int, int, int, int, int, int, int, int |  | void | ✘ |
| drawTexture | ResourceLocation, int, int, int, int |  | void | ✘ |
| drawTexture | ResourceLocation, int, int, int, int, int, int, int, int |  | void | ✘ |
| getWindow |  |  | Window | ✘ |
| getPartialTick |  |  | float | ✘ |
| scale | float, float, float |  | void | ✘ |
| scale | float, float |  | void | ✘ |
| pushPose |  |  | void | ✘ |
| translate | float, float, float |  | void | ✘ |
| translate | float, float |  | void | ✘ |
| rotationDegreesX | float |  | void | ✘ |
| rotationDegreesY | float |  | void | ✘ |
| rotationDegreesZ | float |  | void | ✘ |
| mulPose | Quaternionf |  | void | ✘ |
| popPose |  |  | void | ✘ |
| getPlayer |  |  | Player | ✘ |
| getEntity |  |  | Entity | ✘ |
| addGameStage | String |  | void | ✘ |
| hasGameStage | String |  | boolean | ✘ |
| removeGameStage | String |  | void | ✘ |
| getLevel |  |  | Level | ✘ |
| getServer |  |  | MinecraftServer | ✘ |
| exit | Object |  | Object | ✘ |
| exit |  |  | Object | ✘ |
| cancel | Object |  | Object | ✘ |
| cancel |  |  | Object | ✘ |
| success | Object |  | Object | ✘ |
| success |  |  | Object | ✘ |


### Documented members:

- `void renderGuiItem(ItemStack var0, int var1, int var2)`

  Parameters:
  - var0: ItemStack
  - var1: int
  - var2: int

```
don's use this in level render, use renderLevelItem
```

- `void addGameStage(String var0)`

  Parameters:
  - var0: String

```
Adds the specified game stage to the player
```

- `boolean hasGameStage(String var0)`

  Parameters:
  - var0: String

```
Checks if the player has the specified game stage
```

- `void removeGameStage(String var0)`

  Parameters:
  - var0: String

```
Removes the specified game stage from the player
```

- `Object exit(Object var0)`

  Parameters:
  - var0: Object

```
Stops the event with the given exit value. Execution will be stopped **immediately**.

`exit` denotes a `default` outcome.
```

- `Object exit()`
```
Stops the event with default exit value. Execution will be stopped **immediately**.

`exit` denotes a `default` outcome.
```

- `Object cancel(Object var0)`

  Parameters:
  - var0: Object

```
Cancels the event with the given exit value. Execution will be stopped **immediately**.

`cancel` denotes a `false` outcome.
```

- `Object cancel()`
```
Cancels the event with default exit value. Execution will be stopped **immediately**.

`cancel` denotes a `false` outcome.
```

- `Object success(Object var0)`

  Parameters:
  - var0: Object

```
Stops the event with the given exit value. Execution will be stopped **immediately**.

`success` denotes a `true` outcome.
```

- `Object success()`
```
Stops the event with default exit value. Execution will be stopped **immediately**.

`success` denotes a `true` outcome.
```



### Example script:

```js
RenderJSEvents.onGuiPostRender((event) => {
	// This space (un)intentionally left blank
});
```

