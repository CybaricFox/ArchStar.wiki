This applies to **alpha0.3.2** and onward

Blocks with an EnergyComponent are each stored in seperate sets in order to control the order in which they are processed.
Energy networks determine what machines are connected to what machines for the purposes of energy transfer.
The network mostly handles itself. Just add an EnergyComponent to your block entity and no other work should be necessary for it to connect to a connected network (Assuming you connected it to a machine or cable). You will need to assign value to some attributes in order for energy to properly process. Use pre-existing machines as a guide.

For reference, Machines fall into 3 categories: 
- CONSUMER - Consumes Energy (Machines)
- PRODUCER - Produces Energy (Generators)
- STORAGE - Holds Energy (Capacitors)