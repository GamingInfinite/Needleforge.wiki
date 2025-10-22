## Tools
1. Awake()
    1. ToolData newTool = NeedleforgePlugin.AddTool("New Tool")
2. HeroController.Start() (Harmony Patch or similar)
    1. You can now use newTool.Item and newTool.isEquipped, but your patch must run after Needleforge.
    2. Any edits to the ToolItem itself (that aren't alr covered by the constructor) go here.

## Crests