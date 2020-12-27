 * [Class](#Class)
 * [Register](#Register)

# Class
```java
You can create a new perk by creating a new class for the perk

import me.MathiasMC.PvPClans.api.Perk;
import me.MathiasMC.PvPClans.data.ClanPlayer;
import org.bukkit.Material;
import org.bukkit.inventory.ItemStack;

import java.util.Arrays;
import java.util.List;

public class TestPerk extends Perk {

    @Override
    public String getIdentifier() {
        return "perk-name";
    }

    @Override
    public ItemStack getItemStack() {
        return new ItemStack(Material.IRON_SWORD);
    }

    @Override
    public String getName() {
        return "Name of item";
    }

    @Override
    public List<String> getLore() {
        return Arrays.asList(" ", "Lore", " ");
    }

    @Override
    public String onRequest(ClanPlayer clanPlayer, String placeholder) {
        if (placeholder.equals("test")) {
            return "Value";
        }
        return null;
    }
}
```

# Register

The class also have other methods like getConfig, getFile, saveConfig where you can store values or options for the perk
```java

TestPerk testPerk = new TestPerk();

testPerk.register();
```