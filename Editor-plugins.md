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

### Plugin settings

#### Extensions

In your plugin you can use extension interfaces to expand Mundus Editor functionality:

Extension interfaces:
- **MenuExtension**:
  - `String getMenuName()`: Here can set the name for plugin's menu item in Plugins menu
  - `void setupRootDialogWidget(RootWidget)`: Here can setup the plugin's widget.
- **TerrainSceneExtension**:
  - `void sceneLoaded(Array<TerrainComponent>)`: Here can get the loaded terrain components at scene loaded.
- **TerrainHoverExtension**:
  - `void hover(TerrainComponent, Vector3)`: Here can get the mouse hover position on the terrain.
- **StatusBarExtension**:
  - `void createStatusBarLabel(LabelWidget)`: Here can create label on statusbar and can set it's label text.
- **RenderExtension**:
  - `RenderableProvider getRenderableProvider()`: Here can pass renderable provider to render it on the scene
- **CustomShaderRenderExtension**:
  - `void render(Camera camera)`: Here can render model with custom shader.
- **EventExtension**:
  - `void manageEvents(PluginEventManager)`: Here can subscribe to editor's events. See events below.
- **ComponentExtension**:
  - `Component.Type getComponentType()`: Returns with the component type what the plugin use.
  - `String getComponentName()`: Returns with the component name.
  - `Component createComponent(GameObject gameObject)`: Creates custom component for given game object.
  - `void setupComponentInspectorWidget(Component, RootWidget)`: Setups widget for custom component for Inspector.
  - `CustomComponentConverter getConverter()`: Returns with converter for load and save properties for custom component.
- **DisposeExtension**:
  - `void dispose()`: This method calls in when the Editor disposes its resources.

#### Editor events

You can subscribe for Editor events.

Subscribable editor events:
- **GameObjectModifiedEvent** : If a game object has modified
- **TerrainAddedEvent**: If a terrain has added
- **TerrainRemovedEvent**: If a terrain has removed
- **TerrainVerticesChangedEvent**: If the user has changed terrain's shape

### Example plugins:

#### ODE4J Physics plugin

![image](https://github.com/user-attachments/assets/93731238-b07c-453c-872a-9d851338f961)

Link:
[https://github.com/Dgzt/mundus-ode4j-plugin](https://github.com/Dgzt/mundus-ode4j-plugin)

#### Recast NavMesh plugin

![image](https://github.com/user-attachments/assets/b97f1942-c939-4418-86ea-abe5cf6103cc)

Link:
[https://github.com/Dgzt/mundus-recast-plugin](https://github.com/Dgzt/mundus-recast-plugin)
