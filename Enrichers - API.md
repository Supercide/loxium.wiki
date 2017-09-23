# Enricher API - How to create and use your own enricher

[![example](./imgs/codepen.io-Example-blue.svg)](https://codepen.io/supercide/pen/aLBoWx)

Enrichers are pretty simple, they have one method called enrich which takes a `LogMessage`. Enrichers only have the ability to add properties and tags, if they change any other information on the LogMessage it will be ignored. 

> There is no limit to how many enrichers you can use but be sure to keep it simple as too many enrichers will start to affect performance.

# Example
Define your enricher

```JS
const userAgentEnricher = {
    enrich: function(logMessage) {
        logMessage.properties['user_agent'] = navigator.userAgent
    }
}
```

Register your enricher when creating the logger. 

> For this example we will also create a console logger to log out the full log message as the default console logger only logs out the message from the log. 

```JS
let builder = new loxium.LogBuilder();

let consoleWriter = {
    write: function(logMessage) {
        console.log(JSON.stringify(logMessage, null, 4))
    }
}
    
let logger = builder.setMinimumLevel(loxium.LogLevel.Debug)
                    .enrichWith(userAgentEnricher)
                    .writeTo(consoleWriter)
                    .build();
```

Log something

```JS
logger.debug((logBuilder) => logBuilder.withMessage('hello world'));
```

Output
```JSON
{
    'level': 1,
    'message': 'hello world',
    'properties': {
        'user_agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/60.0.3112.113 Safari/537.36'
    },
    'tags': []
}
```

It's as simple as that. To see a live code demo on code pen click here or see below

