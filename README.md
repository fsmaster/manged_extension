backgrou# manged_extension
managed chrome extension example


background.js
```
console.log("hello world");
if (chrome.storage && chrome.storage.managed) {
  chrome.storage.managed.get("settings", function(result) {
    console.log("v1:", result.settings ? result.settings.v1 : "undefined");
    console.log("v2:", result.settings ? result.settings.v2 : "undefined");
  });
} else {
  console.log("Managed storage not available");
}
```

manifest.json
```
{
  "manifest_version": 3,
  "name": "Hello World",
  "version": "1.0",
  "background": {
    "service_worker": "background.js"
  },
  "storage": {
    "managed_schema": "schema.json"
  },
"permissions": [
    "storage"
  ],
  "update_url": "https://url/hello/updates.xml"
}
```

schema.json
```
{
  "type": "object",
  "properties": {
    "settings": {
      "title": "Settings configuration",
      "type": "object",
      "id": "Settings",
      "properties": {
        "v1": {
          "type": "string"
        },
        "v2": {
          "type": "string"
        }
      }
    }
  }
}
```

google AC managed configuration
```
{
  "settings": {
    "Value": {
      "v1": "var1",
      "v2": "var2"
    }
  }
}
```
