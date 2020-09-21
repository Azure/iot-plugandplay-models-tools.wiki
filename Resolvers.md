>Resolution is the process of getting all required interfaces associated to a given `dtmi`.

Models available in the Model Repo can be _resolved_ by Model Resolver Client (s) using a signature similar like:

```c
string[] dtdlInterfaces = resolver('dtmi:com:example:TemperatureController;1')
```
The resolver is responsible for:

1. Allow to configure different Model Repositories (federation)
1. If none is configured , it will use the Public Device Model Repository by default
1. Convert the DTMI to a relative path, as described in the [[Resolution-Convention]]
1. All interface dependencies, from `extends` and `@Component` will be retrieved from
   1. A `.expanded.json` file with all the dependencies already flattened in an array
   1. Calculating the dependencies using the `expand` algorithm in the client
1. Allow to acquire the interfaces ahead of time (before parsing)
1. Allow to configure the DTDL parser to _resolve_ on demand

## Calculate Dependencies

DTDL v2 allows to reference external interfaces in `extends` and `@Component`:

- There is only one level of nested `@Component`
- `extends` can have multiple levels and can contain components.







