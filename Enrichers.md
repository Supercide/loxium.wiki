# Enrichers

# What are Enrichers?
Enrichers provide a way of adding extra information to all of your logs. you may want you use enrichers to add contextual information such as the page the user was on when a log was created an example of this would be:

```JS
// Create your enricher. Enrichers get run on every log message
let locationEnricher = {
    enrich: function(logMessage) {
        // add some contextual information
        logMessage.properties['location'] = window.location.href;
    }
}

// Create your writer. Writers are the place where you determine
// how your logs get serialised and where they are writter out,
// be it the console window or shipped off to a server.
let consoleWriter = {
    write: function(logMessage) {
        console.log(JSON.stringify(logMessage))
    }
}

// build your logger
let logger = new loxium.LogBuilder()
                       .withEnricher(locationEnricher)
                       .withWriter(consoleWriter)
                       .withLevel(loxium.LogLevel.Debug)
                       .build();

let ticketId = 1234567;

// log some interesting information
logger.information(builder => builder.withMessage("User created ticket")
                                     .withProperty("ticket_id", ticketId));
```

this will result in the following output

- `TODO put output here`