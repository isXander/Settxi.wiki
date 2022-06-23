All together now! This is how you use Settxi!

# Basic use-case
This demonstrates how to make a super simple settings class, no serialization, no nothing.

First, make an Object or a Class that implements `ConfigProcessor`
```kt
import dev.isxander.settxi.ConfigProcessor

object MySettingsObject : ConfigProcessor {

}
```

Next, you need to initialise your settings list. You can use any type, as long as its mutable.
```kt
import dev.isxander.settxi.ConfigProcessor
import dev.isxander.settxi.Setting

object MySettingsObject : ConfigProcessor {
    override val settings = mutableListOf<Setting<*>>()
}
```

You are all done with boilerplate! You can now start adding settings to your class! Check out more about settings on the [[Settings]] page.
```kt
import dev.isxander.settxi.ConfigProcessor
import dev.isxander.settxi.Setting
import dev.isxander.settxi.impl.*

object MySettingsObject : ConfigProcessor {
    override val settings = mutableListOf<Setting<*>>()

    var myBoolean by boolean(true) {
        name = "Boolean Setting"
        category = "Examples"
        description = "An example that demonstrates how to add a boolean setting"
    }
}
```
By invoking `boolean()` the setting is automagically added to the `settings` list you defined. How cool!

# Import and export settings
For a *slightly* more practical use-case, you may want to save and load (import/export) the settings if a user modifies them. 

For this example, we are going to modify our [basic example](#basic-use-case) a little bit. Instead of implementing `ConfigProcessor`, we are going to extend `SettxiConfig` instead. We also don't need to define `settings` either as it is already implemented as a `MutableList` you can always override this though.

This class has two abstract functions, `import()` and `export()` that we have to implement.
```kt
import dev.isxander.settxi.Setting
import dev.isxander.settxi.impl.*
import dev.isxander.settxi.serialization.SettxiConfig

object MySettingsObject : SettxiConfig() {
    var myBoolean by boolean(true) {
        name = "Boolean Setting"
        category = "Examples"
        description = "An example that demonstrates how to add a boolean setting"
    }

    override fun import() {
        for (setting in this.settings) {
             // however you want to load the setting values, do it here, and convert them into
             // a PrimitiveType (check javadoc) which can then be set here
             setting.setSerialized(PrimitiveType.of(true))
        }
    }

    override fun export() {
        for (setting in this.settings) {
            val primitiveType = setting.serializedValue // you can convert PrimitiveType into whatever you need to export.
        }
    }
}
```
