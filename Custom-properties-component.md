### What is custom properties component?

Here you can store key-value pairs what you can get in runtime.

**This component will be in the version 0.5.0 and available on master branch.**

### Usage in Editor

You should [select](Game-object-components) `CUSTOM_PROPERTIES` value in dropdown and click to `Add component` button.

![image](https://github.com/JamesTKhan/Mundus/assets/1684274/205be751-1c69-4f26-8003-a43614a9d210)

After this the custom properties component added to the game object and visible in the `Inspector`.

![image](https://github.com/JamesTKhan/Mundus/assets/1684274/f5c04682-0665-4403-9b00-8eb9e9bedede)

You can add key-value pairs and remove them with the **X** button.

![image](https://github.com/JamesTKhan/Mundus/assets/1684274/542a0b43-e194-408b-84cb-e3f0658e07fe)

### Usage in runtime

```java
GameObject go = getYourGameObject();
CustomPropertiesComponent component = (CustomPropertiesComponent) go.findComponentByType(Component.Type.CUSTOM_PROPERTIES);
String hp = component.get("hp");
Gdx.app.log("", "HP: " + hp);
```