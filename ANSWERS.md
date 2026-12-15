# Node.js and npm Answers

## Node.js

1. **What is Node.js? Is it a language, a framework, or something else?**

   Node.js is an open-source, cross-platform JavaScript runtime environment, not a programming language or a framework. It lets JavaScript run outside a browser and provides APIs for tasks such as networking and the filesystem.

2. **What is V8 and why does Node.js use it?**

   V8 is Google's JavaScript engine, the engine that powers Chrome and executes JavaScript code. Node.js uses V8 to compile and run JavaScript efficiently outside the browser.

3. **What does "non-blocking I/O" mean? How can one Node.js process handle thousands of requests?**

   Non-blocking I/O means that an operation such as a network or database request does not make the JavaScript thread wait idly for the result. Node.js registers an asynchronous continuation and keeps processing other work; it resumes the operation when the result is ready, allowing a single process to manage thousands of concurrent connections.

## Node.js and the browser

4. **Give two things you can use in the browser but not in Node.js, and two things you can use in Node.js but not in the browser.**

   Browser-only examples include `window` and `document`, along with DOM and browser Web Platform APIs such as cookies. Node.js-only examples include direct filesystem access through the `node:fs` module and operating-system or process APIs, for example `process.env`.

5. **Why can a Node.js developer use the newest JavaScript features, when a front-end developer often can't?**

   A Node.js developer chooses the Node.js version used by the server, so the installed V8 engine can support modern ECMAScript features. A front-end developer must support many different browsers and versions, whose JavaScript support cannot be controlled by the developer.

## npm

6. **What does `npm install` do in a folder that has a `package.json`? Where do the packages go?**

   `npm install` reads `package.json` and installs the declared dependencies and their transitive dependencies. The packages are placed in a `node_modules` folder in the project.

7. **What is the difference between `dependencies` and `devDependencies`? Which flag adds a package to each one?**

   `dependencies` contains packages needed by the application when it runs, while `devDependencies` contains packages used for development tasks such as testing or building. `npm install --save <package>` (or `-S`) adds to `dependencies`, and `npm install --save-dev <package>` (or `-D`) adds to `devDependencies`.

8. **What is an npm script? Write the `package.json` lines for a script called `dev` and the command to run it.**

   An npm script is a named command stored in `package.json` that provides a convenient alias for a terminal task.

   ```json
   "scripts": {
     "dev": "node server.js"
   }
   ```

   Run it with:

   ```sh
   npm run dev
   ```

9. **What does `^1.4.2` mean in `package.json`? And `~1.4.2`?**

   `^1.4.2` accepts compatible updates from `1.4.2` up to, but not including, `2.0.0`, including later minor and patch releases. `~1.4.2` is narrower: it accepts patch updates from `1.4.2` up to, but not including, `1.5.0`.

10. **What is `package-lock.json` for? Should you commit it? Should you commit `node_modules/`?**

    `package-lock.json` records the exact dependency tree and resolved package information so subsequent installs reproduce the same versions. It should be committed to source control. `node_modules/` should not normally be committed because it is generated locally and can be reconstructed with npm.

## CommonJS and ES Modules

11. **Write the same export and import in CommonJS and in ESM.**

    CommonJS:

    ```javascript
    // addTwo.js
    function addTwo(number) {
      return number + 2;
    }
    module.exports = { addTwo };
    ```

    ```javascript
    // main.js
    const { addTwo } = require("./addTwo");
    console.log(addTwo(4));
    ```

    ESM:

    ```javascript
    // addTwo.js
    export function addTwo(number) {
      return number + 2;
    }
    ```

    ```javascript
    // main.js
    import { addTwo } from "./addTwo.js";
    console.log(addTwo(4));
    ```

12. **Give two ways to make Node.js treat a file as an ES module.**

    Add `"type": "module"` to `package.json`, which makes `.js` files in the package use ESM. Alternatively, use the `.mjs` file extension for an individual ES module file.

13. **Give two differences between CommonJS and ESM, apart from the syntax.**

    CommonJS loads modules synchronously and is cached through `require.cache`, while ESM uses asynchronous loading and has a separate module cache. ESM also supports static analysis and tree shaking, top-level `await`, and native browser interoperability; CommonJS does not.

14. **Which one should you use in a new project, and why?**

    A new project should use ESM because it is the standardized JavaScript module system, works consistently in Node.js and browsers, and supports modern features such as static analysis and top-level `await`. CommonJS remains important for existing projects and older dependencies.
