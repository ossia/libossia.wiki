## Supported features

This page lists the features from libossia supported for each frontend. 


| libossia  | [C](https://github.com/OSSIA/libossia/tree/master/OSSIA/ossia-c) | [C++98](https://github.com/OSSIA/libossia/tree/master/OSSIA/ossia-cpp) | [Pd](https://github.com/OSSIA/libossia/tree/master/OSSIA/ossia-pd) | [Max](https://github.com/OSSIA/libossia/tree/master/OSSIA/ossia-max) | [QML](https://github.com/OSSIA/libossia/tree/master/OSSIA/ossia-qt) | [Python](https://github.com/OSSIA/libossia/tree/master/OSSIA/ossia-python) | SC | [ofx](https://github.com/OSSIA/ofxOSSIA) | [Unity](https://github.com/jcelerier/ossia-unity3d) | [Java](https://github.com/OSSIA/libossia/tree/master/OSSIA/ossia-java) |
| - | - | - | - | - | - | - | - | - | - | - |
| Local device | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ❌ |
| Remote device | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ❓ | ❓ | ❌ | ❌ |
| Address properties | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ❌ |
| Extended properties | ✔ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Address callbacks | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ❓ | ✔ | ✔ | ❌ |
| Device callbacks | ✔ | ❌ | ✔ | ❌ | ❌ | ❌ | ❌ | ❌ | ✔ | ❌ |
| Logging | ✔ | ❌ | ❌ | ✔ | ✔  | ❌ | ❓ | ❌ | ❌ | ❌ |
| Presets | ✔ | ❌ | ❌ | ❌ | ✔  | ❌ | ❓ | ❌ | ✔ | ❌ |
| Preset instances | ❌ | ❌ | ❌ | ❌ | ✔  | ❌ | ❓ | ❌ | ❌ | ❌ |
| MIDI | ✔ | ❌ | ✔ | ✔ | ✔ | ✔ | ❓ | ❓ | ❌ | ❌ |
| OSC | ✔ | ❌ | ✔ | ✔ | ✔ | ✔ | ❓ | ❓ | ✔ | ❌ |
| OSCQuery | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ❌ |
| OSCQuery instances | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Minuit | ✔ | ❌ | ✔ | ✔ | ✔ | ✔ | ❓ | ❓ | ✔ | ❌ |
| Raw messages | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Bundles | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Pattern matching | ✔ | ❌ | ✔ | ❌ | ❌ | ❌ | ❌ | ❌ | ✔ | ❌ |
| Brace expansion | ✔ | ❌ | ✔ | ❌ | ❌ | ❌ | ❌ | ❌ | ✔ | ❌ |

## Description of the features

### Local device

Ability to create a local device for the application.

### Remote device

Ability to connect to an existing device and exchange messages with it

### Address properties

Being able to get & set various properties on addresses : domain, accesss mode, description, etc.

### Extended properties

Being able to get & set less common properties: critical, hidden, etc

### Address callbacks

Being able to do something in reaction to a value being received through the network

### Device callbacks

Being able to do something in reaction to a node being created, removed, etc

### Logging 

Being able to use the libossia logging facilities

### Preset

Being able to load & save preset files

### Preset instances

Being able to create new objects in reaction to the loading of a preset

### MIDI, OSC, OSCQuery

Being able to create the relevant protocol

### OSCQuery instances

Being able to create and remove objects in reaction to OSCQuery messages

### Bundle

Sending messages as bundles

### Raw messages

Being able to send messages without the node actually existing in the tree, e.g. like a "basic" OSC library

### Pattern matching

Being able to send and receive messages according to OSC pattern matching addresses 

### Brace expansion

Being able to create address according to brace expansion patterns

## Binaries

| Feature | libossia | [C](https://github.com/OSSIA/libossia/tree/master/OSSIA/ossia-c) | [C++98](https://github.com/OSSIA/libossia/tree/master/OSSIA/ossia-cpp) | [Pd](https://github.com/OSSIA/libossia/tree/master/OSSIA/ossia-pd) | [Max](https://github.com/OSSIA/libossia/tree/master/OSSIA/ossia-max) | [QML](https://github.com/OSSIA/libossia/tree/master/OSSIA/ossia-qt) | [Python](https://github.com/OSSIA/libossia/tree/master/OSSIA/ossia-python) | SC | [ofx](https://github.com/OSSIA/ofxOSSIA) | [Unity](https://github.com/jcelerier/ossia-unity3d) | [Java](https://github.com/OSSIA/libossia/tree/master/OSSIA/ossia-java) |
| - | - | - | - | - | - | - | - | - | - | - | - | 
| macOS     | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ❌ | ❌ | ✔ | ❌ |
| Windows   | ✔ | ✔ | ✔ | ✔ | ✔ | ❌ | ❌ | ❌ | ❌ | ✔ | ❌ |
| Debian    | ✔ | ✔ | ✔ | ✔ | __N/A__ | ✔ | ✔ | ❌ | ❌ | ❌ | ❌ |
| Ubuntu    | ✔ | ✔ | ✔ | ✔ | __N/A__ | ✔ | ✔ | ❌ | ❌ | ❌ | ❌ |
| Raspberry | ❌ | ❌ | ❌ | ❌ | __N/A__ | ❌ | ❌ | ❌ | ❌ | __N/A__ | ❌ |
| Android   | ❌ | ❌ | ❌ | ❌ | __N/A__ | __N/A__ | ❌ | ❌ | ❌ | ❌ | ❌ |
| iOS       | ❌ | ❌ | ❌ | ❌ | __N/A__ | __N/A__ | ❌ | ❌ | ❌ | ❌ | __N/A__ |
| WASM      | ❌ | ❌ | ❌ | __N/A__ | __N/A__ | __N/A__ | __N/A__ | __N/A__ | __N/A__ | __N/A__ | __N/A__ |

## Metadatas

| Feature | libossia | [C](https://github.com/OSSIA/libossia/tree/master/OSSIA/ossia-c) | [C++98](https://github.com/OSSIA/libossia/tree/master/OSSIA/ossia-cpp) | [Pd](https://github.com/OSSIA/libossia/tree/master/OSSIA/ossia-pd) | [Max](https://github.com/OSSIA/libossia/tree/master/OSSIA/ossia-max) | [QML](https://github.com/OSSIA/libossia/tree/master/OSSIA/ossia-qt) | [Python](https://github.com/OSSIA/libossia/tree/master/OSSIA/ossia-python) | SC | [ofx](https://github.com/OSSIA/ofxOSSIA) | [Unity](https://github.com/jcelerier/ossia-unity3d) | [Java](https://github.com/OSSIA/libossia/tree/master/OSSIA/ossia-java) |
| - | - | - | - | - | - | - | - | - | - | - | - | 
| Examples | ✔ | ✔ | ✔ | ✔ | ❌ | ❌ | ❌ | ❌ | ❌ | ✔ | ❌ |
| Documentation | ✔ | ✔ | ❌ | ✔ | ✔ | ❌ | ❌ | ❌ | ❌ | ✔ | ❌ |
| Code documentation | ✔ | ✔ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Tests | ✔ | ✔ | ✔ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Build procedure | ✔ | ✔ | ✔ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
