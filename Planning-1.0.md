### Intro

`StreamSO` (ScriptableObject) is in the context of dependencyInjection frameworks the data container. 

`StreamManager` will hold dictionary of types to Streams. Each stream will be registered by the instance type, allowing for only one of type to be registered at any point. This still allows multiple SO of the same type to exist in the project folder, this benefits in two cases. (1) If we needed to fully separate tests from game. (2) If we needed each level to have it's own LevelStream asset to ensure level data containment.

### Streams
1. `DynamicStream`
    - No separation between binding and resolve phases (runtime volatility)
2. `ManagedStream`
    - Two phases (binding and resolve), incorrect use will trip asserts
    - Allow for FloodStreamRequirement attribute usage (in order to switch from resolve to bind phase, requirements need to be bound), again will trip asserts

### Attributes
1. Flood (Class)
    - Marks the object as "floodable", will generate PreConstruct, Construct and PostConstruct methods
2. FloodResolve (Field)
    - Constructor requirements: Type targetType
    - Marks the field for resolve in Construct method
3. FloodStreamRequierement (Class)
    - Constructor requirements: Type targetType
    - Adds requirement to a ManagedStream

### Contracts
1. Instance
     - Bind instance to stream
2. Transient
     - Bind factory method to stream

### Misc
class `StreamLifetimeBehavior` - Registers assigned stream lifetime to behaviors Awake/Destroy