_Optional Requirement_

The public DMR uses a publishing pipeline to copy the latest version available in the `main` branch to the public storage account. During this process we copy not only the individual interfaces, but also the `expanded` version with the full dependency chain.

Additionally, the publishing process will produce two files:

## `metadata.json`

```
{
  "commitId": "1aef208a5dd7df058f46058fbb565dda5876fccd",
  "features": {
    "expanded": true,
    "index": true
  },
  "publishDateUtc": "2021-04-12T23:52:29.820611+00:00",
  "sourceRepo": "digimaun/iot-plugandplay-models",
  "totalModelCount": 331
}
```

## `index.json`

See [[Model Index]]