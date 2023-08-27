# Imports

You need import: 
> PlaceholdersAPI

You can find it in releases.

# Create placeholder 

Placeholder class example:

```cs
public class CoolPlaceholder : IPlaceholder
{
    public string Name => "Cool placeholder";

    public string Identifier => "cool";

    public string Author => "SpGerg";

    public string Description => "Just cool placeholder, lol.";

    public string OnPlaceholderRequest(Player player, string identifier)
    {
        if (identifier == "placeholder")
        {
             return "Coolest placeholder in the world.";
        }
        else if (identifier == "placeholder2")
        {
            return "Coolest placeholder again?";
        }

        return null;
    }
}
```
Placeholder example:

> cool_placeholder

> just-good_placeholder

> identifier_placeholder

(**DONT** use _ in identifier)

After making placeholder class you need register this:
```cs
public override void OnEnabled()
{
    PLAPI.Register(new CoolPlaceholder());

    base.OnEnabled();
}
```

# Using 
After creating a placeholder, you can use it like this (It is other project):
```cs
public static void OnPlayerJump(JumpingEventArgs ev)
{
    ev.Player.Broadcast(2, PLAPI.SetPlaceholders(ev.Player, "Placeholder: {cool_placeholder}"));

    Timing.CallDelayed(3f, () =>
    {
    ev.Player.Broadcast(2, PLAPI.SetPlaceholders(ev.Player, "Placeholder: {just-good_placeholder2}"));
    });
}
```

![First broadcast](https://i.imgur.com/YwSAORa.png)
![Second broadcast](https://i.imgur.com/3bd0xbR.png)
