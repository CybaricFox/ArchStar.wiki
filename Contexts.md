This applies to **alpha0.3.2** and onward

A context is a small class that contains a collection of data. The purpose of these classes is to simplify moving data around. Contexts will usually contain an isValid variable to determine if the context was created successfully or not.

# Built-In Contexts
## EssentialContext
Contains:
- Block Position - pos
- WorldChunk - chunk
- World - world
- BlockStateInfo - info

EssentialContext is used almost everywhere as it's vital to obtaining Block Entities from ArchLibrary. It contains most of the data you need to get any information from the block entity such as components, states, and the block type.

## TickContext
Contains:
- Block Section
- Chunk Section
- Block Component Chunk

TickContext is used within ticking systems. Every ticking system requires these 3 attributes, so I combined them into a single context.