First, download the plugin template to your working dir.
What you need to do is just modify the content in "PluginMain" amd implement the function you want.

The following code shows how to print the text when the search bar text changed.
You can check the JavaDoc to see more information about the interface and the function in detail.

JavaDoc:https://xuanxuqaq.github.io/index.html

```java
public class PluginMain extends Plugin {
    @Override
    public void textChanged(String text) {
        System.out.println(text);
    }

    @Override
    public void loadPlugin() {
        System.out.println("plugin loaded");
    }

    @Override
    public void unloadPlugin() {
        System.out.println("plugin unloaded");
    }
}
```

You also need to define the entry class of the plugin in the "src/main/resources/PluginInfo.json".

Note: The plugin file name must be the same as the plugin name defined in the PluginInfo.json file.
For example, if the plugin name is defined in PluginInfo.json as "ExamplePlugin", the plugin file name must be "ExamplePlugin.jar".
```json
{
  "className" : "FileEngine.Example.Plugin.PluginMain",
  "identifier" : "example",
  "name" : "ExamplePlugin"
}
```