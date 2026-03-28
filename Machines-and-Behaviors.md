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
To register a custom behavior, go into your main plugin source file and call:

MachineBehaviourRegistry.register(YourBlockId, YourBehaviourClass::new);

The machine component will automatically set its behavior when it is loaded in.

## Override Prior Behavior
The registry also contains the override function to replace an entry in the registry.
This is useful if your mod changes how a certain machine behaves.
Like the register function, the override must be made in the main source file of your mod.
(The override function has not been tested and may not work as expected)

# Built-In Behaviors
## CommonConsumer
As the name implies, this behavior is the most commonly used behavior of all consumers. It simply checks if its energy buffer is full, and makes a WITHDRAW request to its network if it is not.
## CommonFueledProducer
This behavior is the most commonly used behavior of all producers. It checks for fuel status from the fuel component, increases its energy buffer based on that information, and then decrements the timer. Additionally, it will make a SEND request to the network in order to send any excess energy to any available storage machines.
## CommonChargableStorage
The most commonly used behavior for energy storage machines. This behavior allows storages to charge chargable items.

# Machine UI
Machine Behavior contains a class reference to a derived class of CommonPage. This section will assume you are trying to use CommonPage.
Machines use the OpenMachineInteraction class to open a ui page. The interaction will open the page assigned to the pageRef variable.
CommonPage handles nearly all of the work for generating the page. The main purpose of the derived page classes is to determine what UI elements to generate in the main container and in what order they should be generated.

For Example:

@Override
    public void build(@Nonnull Ref<EntityStore> ref, @Nonnull UICommandBuilder uiCommandBuilder, @Nonnull UIEventBuilder uiEventBuilder, @Nonnull Store<EntityStore> store) {
        super.build(ref, uiCommandBuilder, uiEventBuilder, store);

        Ref<ChunkStore> blockRef = ArchLibrary.getBlockEntity(ref.getStore().getExternalData().getWorld(), pos);

        ChargerComponent chargerComponent = blockRef.getStore().getComponent(blockRef, ChargerComponent.getComponentType());
        addUI("Charger", chargerComponent);
        enableItemGridEventBindings(uiEventBuilder, "Charger");

        addEnergyUI(ref);

        OutputComponent outputComponent = blockRef.getStore().getComponent(blockRef, OutputComponent.getComponentType());
        addUI("Output", outputComponent);

        globalBuilder = null;
        isValid = true;
    }

The UI elements that are generated are the ChargerUI, EnergyUI, and OutputUI in that order.
Additionally, the CommonUI uses a Globally assigned builder to update the UI. You should NEVER send a uiBuilder when using CommonPage! Always assign changes to the globalBuilder! The globalBuilder is automatically sent at the start of the game tick and immediately reset, ensuring it is always available.