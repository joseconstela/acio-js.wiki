# Embed
```
<script src="/aciojs.js"></script>
<script>
  aciojs.load("JOBS_SERVER_URL");
  aciojs.start();
</script>
```

# Debugging

Acio.js library provides a method ```debug``` to set your own debugging handling function.

```
<script>
  aciojs.debug(function(debug) {
    // debug.source
    // debug.text
    // debug.data
  });
</script>
```

The call for the function will contain one object as its only parameter, containing:

|Parameter||Type|Description|Example|
|---|---|---|---|---|
|source||string|Name of the Acio.js component triggering the debug.|```worker```, ```core```, ```socket```, ```storage```|
|text||string|Debug message||
|data|optional|object|Additional information related to the debugged event|For a worker job result: ```{jobId:'xyz', result: {}, workerId: 4}```|

Check for [aciojs-panel/demo](https://github.com/joseconstela/acio-js-panel/blob/master/client/modules/demo/templates.html) for a real example.