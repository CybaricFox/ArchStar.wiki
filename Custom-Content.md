# Energy Networking
This applies to **alpha0.2.1** and onward

Machines fall into 3 categories: 
- CONSUMER - Consumes Energy (Machines)
- PRODUCER - Produces Energy (Generators)
- STORAGE - Holds Energy (Capacitors)

All energy components contain an EnergyBehaviour object that implements an IEnergyRunnable.
Through this, all machines can be given unique processing instructions when run() is called.
Behaviour is set when the energy component is added to the entity. While it can technically be changed during runtime, it is not recommended.

## Creating A New Behaviour
To create a new behaviour, create a new class that extends EnergyBehaviour and override the run function.
Place your custom code inside the run function and do not call super.

## Registering Your Custom Behaviour
Behaviours are registered during startup using the EnergyBehaviorRegistry.
Every machine must map its id to the behaviour class it uses. If a machine does not have a proper mapping, the game will crash.
To register a custom behaviour, go into your main plugin source file and call:

EnergyBehaviourRegistry.register(YourBlockId, YourBehaviourClass::new);

The energy component will automatically set its behaviour when it is loaded in.

## Override Prior Behaviour
The registry also contains the override function to replace an entry in the registry.
This is useful if your mod changes how a certain machine behaves.
Like the register function, the override must be made in the main source file of your mod.
(The override function has not been tested and may not work)

# Built-In Behaviours
## CommonConsumer
As the name implies, this behaviour is the most commonly used behaviour of all consumers. It simply checks if its energy buffer is full, and makes a WITHDRAW request to its network if it is not.
## CommonFueledProducer
This behaviour is the most commonly used behaviour of all producers. It checks for fuel status from the fuel component, increases its energy buffer based on that information, and then decrements the timer. In a future update, it will also make a SEND request to the network in order to fill storages.
## CommonChargableStorage
While not yet implemented, common chargable storage will be the most commonly used behaviour for storages that can charge items. 

# Common Contexts
## EssentialContext
Contains:
- Block Position - pos
- WorldChunk - chunk
- World - world
- BlockStateInfo - info

EssentialContext is used almost everywhere as it's vital to obtaining Block Entities from ArchLibrary. It contains most of the data you need to get any information from the block entity such as components, states, and the block type.