## Configuration topics

Configuration is central to Essentials. On this page we will cover configuration-related topics, including the important concept of configure-first and some details about the config file process.

#### Classes Referenced

* `PepperDash.Essentials.Core.Config.DeviceConfig`

### Configure-first development

One of the primary concepts that has been adopted and must be adhered to when writing for Essentials framework is the concept of "configure first."  The simple version is: Write what you need to do in the related configuration file (and configuration tool) first, then write the code that runs from that configuration. This ensures that the running code can actually be configured in the "flat" structure of devices and rooms that Essentials uses. 

Often, code is written and tested first, and then handed to the developer of a configuration tool, only to discover that the object structure in the program is incompatible with the best ways to write the tool. This creates spaghetti code in config tools and tends to create tighter-coupling between objects than we desire to have.  Later on a modified version of something is desired, and because the code was written in such a specific fashion, the code is hard to refactor into a new something, and the config tool becomes even more convoluted.  The more-modern versions of configuration tools that are just starting to come out are very modular, and componentized.  We want to ensure as much re-use of these modules as possible, with extensions and added features added on, rather than complete rewrites of similar things, and in our running systems, we want to ensure as much flexibility in design as possible, eliminating multiple classes and type with similar code. 

### Configuration reader process

At the heart of the Essentials framework is the configuration system.  While not technically necessary for a system written with the Essentials framework, it is the preferred and currently, the only way to build an Essentials system. The configuration file is JSON, and well-defined (but not well documented, yet). It is comprised of blocks:

* info (object) Contains metadata about the config file
* devices (array) Contains, well, the devices we intend to build and load
* rooms (array, typically only one) Contains the rooms we need
* sourceLists (object) Used by one or more rooms to represent list(s) of sources for those rooms
* tieLines (array) Used by the routing system to discover routing between sources and displays

In addition, a downloaded portal config file will most likely be in a template/system form, meaning that the file contains two main objects, representing the template configuration and its system-level overrides. Other metadata, such as Portal UUIDs or URLs may be present.

At startup, the configuration file is read, and a ReadyEvent is fired. Upon being ready, that configuration is loaded by the ConfigReader.LoadConfig() method. The template and system are merged into a single configuration object, and that object is then deserialized into configuration wrapper classes that define most of the structure of the program to be built.  (Custom configuration objects were built to allow for better type handling rather than using JToken methods to parse out error-prone property names.)

For example, a `DeviceConfig` object:

```csharp
namespace PepperDash.Essentials.Core.Config
{
    public class DeviceConfig
    {
        [JsonProperty("key")]
        public string Key { get; set; }
 
        [JsonProperty("uid")]
        public int Uid { get; set; }
 
        [JsonProperty("name")]
        public string Name { get; set; }
 
        [JsonProperty("group")]
        public string Group { get; set; }
 
        [JsonProperty("type")]
        public string Type { get; set; }
 
        [JsonProperty("properties")]
        [JsonConverter(typeof(DevicePropertiesConverter))]
        public JToken Properties { get; set; }
    }
}
```
_Every_ `Device` present must adhere to those five properties plus a properties object. The properties object will have it's own deserialization helpers, depending on what it's structure is.

Once the ConfigReader has successfully read and deserialized the config file, then `ControlSystem.Load()` is called. This does the following in order:

1. Loads Devices
2. Loads TieLines
3. Loads Rooms
4. Loads LogoServer
5. Activation sequence

This ordering ensures that all devices are at least present before building tie lines and rooms.  Rooms can be built with their required devices being present.  In principle, this could break from the loosely-coupled goal we have described, but it is the most-clear way to build the system in code. The goal is still to build a room class that doesn't have functional dependencies on devices that may not be ready for use.

In each device/room step, a device factory process is called. We call subsequent device factory methods in the various libraries that make up Essentials until one of them returns a functional device.  This allows us to break up the factory process into individual libraries, and not have a huge master list of types and build procedures.  Here's part of the code:

```csharp
// Try local factories first
var newDev = DeviceFactory.GetDevice(devConf);

if (newDev == null)
    newDev = BridgeFactory.GetDevice(devConf);

// Then associated library factories
if (newDev == null)
    newDev = PepperDash.Essentials.Core.DeviceFactory.GetDevice(devConf);
if (newDev == null)
    newDev = PepperDash.Essentials.Devices.Common.DeviceFactory.GetDevice(devConf);
if (newDev == null)
    newDev = PepperDash.Essentials.DM.DeviceFactory.GetDevice(devConf);
if (newDev == null)
    newDev = PepperDash.Essentials.Devices.Displays.DisplayDeviceFactory.GetDevice(devConf);
```

In each respective factory, or device constructor, the config's properties object is either converted to a config object or read from using `JToken` methods. This builds the device which may be ready to go, or may require activation as described above.

A similar process is carried out for rooms, but as of now, the room types are so few that they are all handled in the `ControlSystem.LoadRooms()` method.

_This process will soon be enhanced by a plug-in mechanism that will drill into dynamically-loaded DLLs and load types from factories in those libraries. This is where custom essentials systems will grow from._

After those five steps, the system will be running. That's it.
