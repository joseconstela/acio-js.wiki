Note that Acio.js jobs are run inside Web Workers.

Due to their multi-threaded behavior, web workers:

|Have access to  |Do not have access to   |
|---|---|
|The navigator object   |The DOM (it's not thread-safe)   |
|The location object (read-only)   |The window object   |
|XMLHttpRequest   |The document object   |
|setTimeout()/clearTimeout() and setInterval()/clearInterval() |The parent object |
|The Application Cache | |
|Importing external scripts using the importScripts() method | |
|Spawning other web workers | |

Apart from the available functions listed above, AcioJS workers have access to:

- JavaScript code imported via ```importScript``` (Acio.js allows you to import libraries in your jobs within the admin panel).

The following methods:

- ```log(object)``` Sends a message back to the Acio.js debugger. See [[Embedding-the-library#debugging]]
- ```extend(object, object)```
- ```result(object, object)```