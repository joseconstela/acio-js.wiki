# Welcome to the acio-js wiki!

This wiki contains the technical documentation for Acio.js library, jobs server and admin panel.

## Technologies overview
Following, an overview on what technologies Acio.js uses.

**The administration panel** is a [MeteorJS](https://www.meteor.com/) application, a JavaScript framework to build realtime web applications with [MongoDB](https://www.mongodb.com/) as database.

**The library** uses [web sockets](https://en.wikipedia.org/wiki/WebSocket) - [socket.io](http://socket.io/) - to collect jobs and deliver results, [web workers](https://en.wikipedia.org/wiki/Web_worker) for client-side secure code execution and [indexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API) for storage.

**The jobs server** is a simple [NodeJS](https://nodejs.org/en/) application running [expressjs](http://expressjs.com/). It's basically a handler for prividing jobs to the clientes, collecting results and  notifying the web workers about job changes.