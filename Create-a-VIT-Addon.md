# Example addon

If you want a simple and quick example on how an VIT addon can be done, simply check out the following example.
> https://github.com/RayzsYT/vit-addons/tree/master/example-addon

<br> <br>

# Getting started

Go to your IDE and create a **Maven project**.
After creating your project, go to your `pom.xml`
and implement the **VIT API** as follow:

```xml
<repositories>
    <repository>
        <id>github</id>
        <url>https://maven.pkg.github.com/rayzsyt/vit</url>
    </repository>
</repositories>


<dependencies>
    <!-- LATEST VERSION: https://github.com/RayzsYT/VIT/packages/2894845 -->
    <dependency>
        <groupId>de.rayzs.vit</groupId>
        <artifactId>vit-api</artifactId>
        <version>LATEST-API-VERSION</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

<br> <br>

# Create an Addon Main class

```java
public class ExampleAddon extends Addon {

    public ExampleAddon(VITAPI api, AddonDescription description) {
        super(api, description);
    }

    @Override
    public void onEnable() { }

    @Override
    public void onDisable() { }
}
```

<br><br>

# Register an event

The [javadocs](https://rayzsyt.github.io/VIT/jd/) shows all possible events you can use.

But to go straight to the point for the sake of simplicity, here's an example on how to register an VIT event:
```java
    @Override
    public void onEnable() {
        api.getEventManager().register(this, new EventAdapter<>(StateChangeEvent.class) {

            @Override
            public void call(StateChangeEvent event) {
                System.out.println("Detected state change! " + event);
            }

        });
    }

```

<br> <br>

# Create an addon.json file

In order for **VIT** to recognise the addon, it will requires an `addon.json` file!
There are **6** elements in total for the `addon.json` for which **4** of those are mandatory!


| Element | Mandatory | What is it?
|---------|-----------|-------------
| id      | yes       | The name of your addon. **Must** be unique!
| author  | yes       | Name of the author of your addon.
| main    | yes       | The path to your addon main class so it can boot properly.
| version | yes       | The version of your addon.
| purpose | no        | Purpose of your addon. Practially just a small description on what your addon does and what it serves for.
| website | no        | Website for more information about your addon.

<br>

Example `addon.json` file:
```json
{
  "id": "test_addon",
  "author": "Rayzs_YT",
  "purpose": "Prints a message in the console once the SessionState changes.",
  "version": "1.0.0",
  "main": "de.rayzs.vit.exampleaddon.ExampleAddon",
  "website": "https://github.com/RayzsYT/VIT"
}
```

<br><br>

# Install an addon

To install an addon, you simply have to put it inside your addons folder.
<br><br>
You can open your addons folder directly inside VIT. For that, go to the upper left ``menu bar`` and click on
``Addons -> Open addons folder``. 

<br>

Alternatively you can also press ``WIN + R`` and enter ``%appdata%/../local/VIT/addons`` to open your addons folder.

<br>

Then simply drag and drop your **addons jar file** into the **addons folder** and reload all VIT addons by
clicking on ``Addons -> Reload all addons`` on the top left ``menu bar``. 
<br>
You can also simply restart VIT. It will boot once all assets have been initialised.