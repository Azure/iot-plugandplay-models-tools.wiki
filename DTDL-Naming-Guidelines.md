# Naming Conventions 

The following sections describe the naming guidelines for digital twin elements that can be used to define interfaces. The key metamodel classes used in DTDL are Interface, Telemetry, Property, Command, Component, and Relationship. 

Before we describe the naming guidelines for these metamodel classes however, we need to introduce a few general conventions that are used across multiple elements of the digital twin language. 

# Element Names 

For contents of Interfaces, single word names or identifiers should start with a lowercase letter. To differentiate words in an identifier or name, the first letter of each word after the first should be uppercase. This is also known as *camelCasing*. 

Acronyms with two letters should be capitalized. Acronyms with three or more letters, should be fully capitalized, but may start with a capital letter followed by a combination of upper/lowercase letters (e.g. IOT and IoT are both allowed). 

Examples: 

```
serialNumber 
temperature 
myIoTData 
```

# Digital Twin Model Identifiers (DTMIs) 

Identifiers for Interfaces must be digital twin model identifiers (DTMIs) described in [Digital Twin Model Identifier](https://github.com/Azure/digital-twin-model-identifier). 

The following naming conventions should be followed: 

The *dtmi:* prefix is always lowercase. 

The organization or company name should be the reverse order of domain segments and always lowercase. 

All subsequent segments are *PascalCased*, with the first letter of each word capitalized. 

Examples: 

```
dtmi:com:contoso:Devices:Refrigerator;1 
dtmi:com:example:Interfaces:AssetTracker;2 
dtmi:com:azure:Area51:Dept42:Thruster;345
```

# Interfaces 

Interfaces share a common set of properties. 

|Property|Data type|Guidance|
|---------|---------|-------|
|@id|DT id|Should follow the guidance for Digital Twin Model Identifiers.|
|description|string|Should contain full sentences, each beginning with a capital letter and ending with appropriate punctuation.|
|displayName|string|Should start with a capital letter. If the display name consists of multiple words, then each word should be capitalized.|

# Telemetry 

The following table lists the properties of the Telemetry class. 

|Property|Data type|Guidance|
|---------|---------|-------|
|name|string|Should follow the Element Names conventions. |
|description|string|Should contain full sentences, each beginning with a capital letter and ending with appropriate punctuation.|
|displayName|string|Should start with a capital letter. If the display name consists of multiple words, then each word should be capitalized.|

Example: 
```json
{ 
    "@type": "Telemetry", 
    "name": "temp", 
    "schema": "double", 
    "comment": "temperature", 
    "description": "This element provides temperature measurements.", 
    "displayName": "Temperature" 
} 
```

# Property 

The following table lists the properties of the Property class. 

|Property|Data type|Guidance|
|---------|---------|-------|
|name|string|Should follow the Element Names conventions. |
|description|string|Should contain full sentences, each beginning with a capital letter and ending with appropriate punctuation.|
|displayName|string|Should start with a capital letter. If the display name consists of multiple words, then each word should be capitalized.|

Example:
 
```json
{ 
    "@type": "Property", 
    "name": "tempSetPoint", 
    "schema": "double", 
    "description": "This property allows to set the target temperature.", 
    "displayName": "Temperature Set Point", 
    "writable": true 
}
```

# Command 

The following table lists the properties of the Command class.

|Property|Data type|Guidance|
|---------|---------|-------|
|name|string|Should follow the Element Names conventions. The command name should be a verb (reboot) or a verb phrase (e.g. moveLeft or moveForward).|
|description|string|Should contain full sentences, each beginning with a capital letter and ending with appropriate punctuation.|
|displayName|string|Should start with a capital letter. If the display name consists of multiple words, then each word should be capitalized.|

Example: 

```json
{ 
    "@type": "Command", 
    "name": "reboot", 
    "description": "This command allows to reboot the asset tracker. Reboot will be performed only if the device is not currently moving; otherwise, the operation will be delayed.", 
    "displayName": "Reboot", 
    "request": { ... }, 
    "response": { ... } 
} 
```

# Complex Schemas 

Complex schemas (Array, Enum, Map, and Object) share a set of common attributes. 

|Property|Data type|Guidance|
|---------|---------|-------|
|name|string|Should follow the Element Names conventions. |
|description|string|Should contain full sentences, each beginning with a capital letter and ending with appropriate punctuation.|
|displayName|string|Should start with a capital letter. If the display name consists of multiple words, then each word should be capitalized.|
