This applies to **alpha0.3.2** and onward

# Overview
All machines contain a machine behavior component. These components store a MachineBehvaior object.
Through this class, all machines can be given unique processing instructions when run() is called.
All behaviors are a derivative of the abstract MachineBehavior class.
Behaviors are registered to the static MachineBehaviorRegistry as a blockId > Behavior mapping.
Behavior is set when the machine component is added to the entity. While it can technically be changed during runtime, it is not recommended.

## Creating A New Behavior
To create a new behavior, create a new class that extends MachineBehavior and override the run function.
Place your custom code inside the run function and then register your behavior.

## Registering Your Custom Behavior
Behaviors are registered during startup using the MachineBehaviorRegistry.
Every machine must map its id to the behavior class it uses. If a machine does not have a proper mapping, the game will crash.
To register a custom behavior class, use the registerBaseBehavior function:
<img width="1109" height="26" alt="image" src="https://github.com/user-attachments/assets/6f7d3379-0e70-4291-bd2f-8c438c4678d5" />
The ids used in this function must be the same. This function registers the existence of your class to the registry.
In order for a machine to use a behavior, it must either be registered in Java or Json. Json is recommended as it allows developers to more easily configure the mod.

**Json**

Machine json's can be found at Server/ArchStarCustom/Machines/Items

<img width="304" height="158" alt="image" src="https://github.com/user-attachments/assets/5b446fc1-3387-4509-b5e8-51a0aa5da7ef" />

* itemId is the id of the machine.
* behaviorId is the id of the behavior it expects to use.
* upgrades contains a list of upgrade ids that the machine can use.

**Java**

The registerMachine function can be called to register a machine to a behavior.
<img width="786" height="37" alt="image" src="https://github.com/user-attachments/assets/0f8e34d9-c4de-4a99-845f-c04bcac7640e" />

The machine component will automatically set its behavior when it is loaded in.

## Override Prior Behavior
As of 0.4.0, the override function is now built into registration. Asset Packs created from the asset editor will be prioritized over the jsons in jar files. Custom jars json files will be prioritized over the json files in ArchStar's jar.

# Built-In Behaviors
## CommonConsumer
As the name implies, this behavior is the most commonly used behavior of all consumers. It simply checks if its energy buffer is full, and makes a WITHDRAW request to its network if it is not.
## CommonFueledProducer
This behavior is the most commonly used behavior of all producers. It checks for fuel status from the fuel component, increases its energy buffer based on that information, and then decrements the timer. Additionally, it will make a SEND request to the network in order to send any excess energy to any available storage machines.
## CommonCapacitor
The most commonly used behavior for energy storage machines. This behavior allows storages to charge chargable items.
## UpgradeStation
The behavior used by the upgrade station (yes, it's coded as a machine). Does nothing but it's needed to use the machine ui.

# Machine UI
Machine Behavior contains a class reference to a derived class of CommonPage. This section will assume you are trying to use CommonPage.
Machines use the OpenMachineInteraction class to open a ui page. The interaction will open the page assigned to the pageRef variable.
CommonPage handles nearly all of the work for generating the page. The main purpose of the derived page classes is to determine what UI elements to generate in the main container and in what order they should be generated.

For Example:
<img width="1381" height="406" alt="image" src="https://github.com/user-attachments/assets/408e7da9-059d-4f79-8403-01fa92ead9f2" />
The UI elements that are generated are the ChargerUI, EnergyUI, and OutputUI in that order.
Additionally, CommonPage uses a Globally assigned builder to update the UI. You should NEVER send a uiBuilder when using CommonPage! Always assign changes to the globalBuilder! The globalBuilder is automatically sent at the start of the game tick and immediately reset, ensuring it is always available.

# Machine Upgrades
Upgrades work similarly to machine behaviors. To create a new upgrade, create a derived class of BaseUpgrade. As of current, upgrades will activate when they are purchased and when they are uninstalled.
* The onPurchase function is called when an upgrade is installed.
* The onUnistall function is called when an upgrade is uninstalled.

Both functions are abstract and are required to be defined in your custom upgrade class.
There is also a parse function as well. This function is used to decode json data into an upgrade instance. Every upgrade must define this function as well.

Example parse function:
<img width="831" height="579" alt="image" src="https://github.com/user-attachments/assets/8d37d01c-93cc-4600-9c8e-1167696cd357" />
## Registering An Upgrade Class
Similarly to machine behaviors, upgrades must be registered via the upgrade registries registerBaseUpgrade function.
<img width="862" height="26" alt="image" src="https://github.com/user-attachments/assets/9d011165-a74e-4729-a9ba-c8072be0dc9f" />

However, unlike machine behvaiors, upgrades must be loaded seperately. This is done through the loadAssets function.
<img width="415" height="30" alt="image" src="https://github.com/user-attachments/assets/fe1778ef-ae1a-421d-bcc6-994be22d5d0b" />

ArchStar automatically handles loading all upgrade json files. These files also work in the same priority order of Packs->Custom Jars->ArchStar. You only need to tell ArchStar when it's safe to load upgrades that use your class (AKA when the registry knows the existence of your upgrade class). Make sure to use the bae upgrades id you used when registering the upgrade.

## Registering Custom Upgrades
Once your custom class is registered, you can now describe instance of your class. This can be done through json or java.

**Json**

Upgrade files are stored in Server/ArchStarCustom/Machines/Upgrades.

<img width="471" height="316" alt="image" src="https://github.com/user-attachments/assets/367ca0f9-15f5-4379-b00d-f7f61ef03aa8" />

* baseUpgradeId is the id that was used when the class was registered.
* id is the id of the upgrade instance
* name is the name of the upgrade that will be displayed in the ui.
* desc is the description used in the tooltip.
* iconPath is the path to the upgrades icon in Common.
* items is a list of itemIds and quantities. These dictate the cost of installing this upgrade.
* Note that additional attributes can be set if you've setup parse to accept them. ConversionId is an additional attribute that tells the conversion upgrade what item to convert to. Other upgrades will ignore this attribute if given.

**Java**

Here is a commented example of the same upgrade instance in Java.

<img width="711" height="298" alt="image" src="https://github.com/user-attachments/assets/35d4aac4-0ba7-4480-a2c1-de4648a89089" />

## Setting up machine behaviors to accept upgrades
This is covered in the machine behaviors section. The Json file for behaviors contains an upgrades attribute. Simply add the id of your upgrade instance to the list and the rest is handled automatically. If you wish to use Java to assign upgrades, use the registerItem function.
<img width="807" height="24" alt="image" src="https://github.com/user-attachments/assets/80c9e609-757e-4be1-8ee3-e692e71605d4" />



