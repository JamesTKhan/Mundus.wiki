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

![image](https://github.com/JamesTKhan/Mundus/assets/1684274/2b845f62-5803-419c-921a-a8c00ff07ba7)

And if you click in to the menu button then you can see your plugin's menu.

![image](https://github.com/JamesTKhan/Mundus/assets/1684274/28a2a882-7032-447c-9ee2-08f09d77151c)

### Plugin customize

If you want change your plugin's name or change your built jar file name [here you can find more information](https://github.com/Dgzt/mundus-editor-plugin-template?tab=readme-ov-file#needs-to-be-changed).

