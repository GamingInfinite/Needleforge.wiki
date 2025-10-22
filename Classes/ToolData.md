### Fields
Sprite? inventorySprite<br>
ToolItemType type<br>
string name

[HeroControllerStart]: ## "Does Not Exist until AFTER HeroController.Start"

ToolItem? [Item][HeroControllerStart]<br>
bool [isEquipped][HeroControllerStart]
```C#
public class ToolData
{
    public Sprite? inventorySprite;
    public ToolItemType type;
    public string name = "";
    
    public ToolItem? Item
    {
        get
        {
            if (HeroController.instance != null)
            {
                foreach(var tool in NeedleforgePlugin.newTools)
                {
                    if (tool.name == name)
                    {
                        return tool;
                    }
                }
            }
            return null;
        }
    }

    public bool IsEquipped
    {
        get
        {
            if (Item != null)
            {
                return Item.IsEquipped;
            }
            return false;
        }
    }
}
```