Note that Acio.js jobs are run inside Web Workers.

http://www.html5rocks.com/en/tutorials/workers/basics/#toc-enviornment

> Due to their multi-threaded behavior, web workers only has access to a subset of JavaScript's features:
> 
> - The navigator object
> - The location object (read-only)
> - XMLHttpRequest
> - setTimeout()/clearTimeout() and setInterval()/clearInterval()
> - The Application Cache
> - Importing external scripts using the importScripts() method
> - Spawning other web workers
> 
> Workers do NOT have access to:
> 
> - The DOM (it's not thread-safe)
> - The window object
> - The document object
> - The parent object

Apart from the available functions listed above, AcioJS workers have access to:

- JavaScript code imported via ```importScript``` (Acio.js allows you to import libraries in your jobs within the admin panel).

The following methods:

- ```log(object)```
- ```extend(object, object)```
- ```result(object, object)```