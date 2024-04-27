The functionality of Mundus Editor can be extended via plugins.

### Plugin template generator

You can generate plugin repository with [Mundus editor plugin template](https://github.com/Dgzt/mundus-editor-plugin-template) repository.

### Plugin build

After you generated a plugin, you can build it with this command:

```sh
./gradlew clean build
```

After you built the plugin you should copy the plugin jar file from `plugin/build/libs/` directory to `<your_home>/.mundus/.plugins/` directory.

### Plugin in Mundus Editor

In the `Log` tab you can see the loaded plugins. Here is the built `your-plugin`.

![image](https://github.com/JamesTKhan/Mundus/assets/1684274/ae208959-72dc-45ca-b231-6dbbd2215b3c)

And in the **Plugins** menu you can see the your plugin's menu button.
