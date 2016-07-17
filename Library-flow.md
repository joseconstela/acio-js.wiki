# What happens on the browser?

This page describes what happens in the final user browser, when it loads a page where the Acio.js library has been embedded.

1. Acio.js gets loaded.
2. The browser calls for `load` method, providing the jobs server endpoint.
3. Acio.js cheks for indexedDB availibity, and creates the database in the browser if needed.
4. Acio.js deploys the workers depending on the conputer's number of CPUs. (-1)
5. The browser calls for `ready` method, indicating to Acio.js it can starts working. i.e. the final user has chosen to allow volunteer computing.
6. Acio.js opens a socket connection with the jobs server.
7. The library starts handling jobs by retrieving them from indexedDB and/or the jobs server and assigning them to each worker.

![Library flow schema](https://raw.githubusercontent.com/joseconstela/acio-js/gh-pages/images/library-flow.png)