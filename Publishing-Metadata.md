_Optional Requirement_

The public DMR uses a publishing pipeline to copy the latest version available in the `main` branch to the public storage account. During this process we copy not only the individual interfaces, but also the `expanded` version with the full dependency chain.

Additionally, the publishing process will produce two additional files:

## `last-snapshot.json`

```
{
  'publishingDate' : 2021-04-21T11:21:01,
  'numOfInterfaces: 345,
  'sourceRepo' : '/Azure/iot-plugandplay-models',
  'commit' : 'c90909a887696c98c..'
  'expanded' : true,
  'index' : true
}
```

## `index.json`

See [[Model Index]]