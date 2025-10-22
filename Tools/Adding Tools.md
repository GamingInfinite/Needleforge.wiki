## Tools 101
Welcome to Tools 101!

To start, use `NeedleforgePlugin.AddTool("Your Tool Name")` to add the tool.

This function returns a [[ToolData]] Class that contains every piece of data the mod needs before creating it, as well as the actual ToolItem* for after it gets created.

`AddTool` will by default create a Yellow Tool that uses the `Spider Strings` Tool image.  Both of these are supported by AddTool, where you can say `AddTool("NeoTool" ToolItemType.Blue, YourSprite)` and it will set these in ToolData to be used in ToolCreation.  For anything else, you will need to edit the created tools after `HeroController.Start()`*.

## Relevant Pages
*See [[Tool and Crest Lifetime]]<br>
**See [[Adding Tool Slots under Crests]]