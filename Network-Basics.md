# Network Basics 

## Initializing a Network

A basic network is defined by two things:
- A Network Signiture (Netsign)
- A value 

### Creating a Netsign
A Netsign describes what type of resources a given network contains. Usually, only one network with a given Netsign is required. 

Netsigns are constructed with a mod’s mod ID and a string of your choise.

```Kotlin
val customNetsign = Netsign(MOD_ID, “power”)
```

### Choosing a value
A value is any class implementing 
`INetworkValue`. EchoLib provides default values called `IntValue` and `FloatValue`.

### Implementing the Network
Networks can be initialised straight in the Mod object, with
`NetworkBuilder`. You have to pass in a function that returns the value’s default value to the builder.

```Kotlin
val POWER_NETWORK = NetworkBuilder(customNetsign, IntValue::zero)
        .build()
```
