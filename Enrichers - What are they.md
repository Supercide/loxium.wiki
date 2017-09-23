# Enrichers - What are they?

Enrichers provide a way of adding extra information to all of your logs. you may want you use enrichers to add contextual information such as the page the user was on when a log was created or add the user agent they was using. When set up it would produce out put containing thi information automatically similar to this

```JSON
{
    'level': 2,
    'message': 'User created ticket',
    'properties': {
        'ticket_id': 1234567,
        'location': 'https://localhost/foo/bar',
        'user_agent': 'Mozilla/5.0 Chrome/60.0.3112.113 Safari/537.36'
    },
    'tags': []
}
```

Where `location` and `user_agent` were added to the log automatically

# Limits

## Performance 
The number of enrichers you can use is limitless, chained method will simple append the enricher to a collection of enrichers to run when logging. There is no limit on the amount of enrichers you can use, but it will hav an affect on performance as it's another thing that is run in the logging pipeline.

## Scope
Enrichers only have the ability to enrich properties and tags. If a property already exists in the logMessage when adding the same property from an enricher, the property that already exists in the logMessage will take priority. Tags are simpler, they are a array of unique strings which will automatically work out if it needs to remove any duplicates.