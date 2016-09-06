Here are the researches I made to make the NightOS performances and security as best as possible. I write it here to permit you learn about some Node.js specificities or if you're simply looking for the security or the performances of your own applications. I hope you'll have a good reading !

# Main notes

## 1. Process system

Each time an application is runned, NightOS make a new Node.js process and a <webview> element.
This new process will load the most part of system files, to have an access to the NightOS native API,
and get the application's main file from the disk.

When this application is loaded, it make a Node.js VM with a few functions and variables and run the
application's code into. When the application wants to access the DOM for example, it needs to require
the native 'window' module which check the app's permissions and allows the access by returning an
object which contains the 'document' property (which is the DOM).

## 2. Virtual Machine

Like I said, NightOS uses a 'Virtual Machine' to run the applications. That VM is created using the
Node.js 'vm' native module. This module was created by the foundation to run untrusted code, and that's
exactly what I'm doing here ;). This module permit to run a given code, in the same process than the
code that creates the VM, but with limiting it's global scope. In fact, we make a sandbox, which is just
a standard JavaScript object, and this sandbox will be used at the script's scope.

Applications can only access to a few functions and variables, for the moment it's just 'require' (not
the Node.js one, this refer to Night.require), 'require_shared', 'NightError' and a few others.

The problem I encoutered during the development is about performances. They were pretty bad, a simple code
that runs a loop one billion times and run just an empty function at each iteration was running about 50 to
100 times slower than when I run it in the Electron's or Chrome's console ! So I was looking for a solution
when I found the good one : the virtual machines are very slow because when they access to their global scopes,
it make calls very slow. So I put the application's code into an IIFE (an anonymous function, see details above)
and now it's running pretty fast. For some scripts it gives crazy results, like the code's I mentionned, it
runs about 2 times faster when runned into a NightOS application ! But when I put the code into an IIFE to run
it into the browser's console, the speed is the same.

```JavaScript
// Exemple of IIFE :
(function() {
  // put your code here
})();
```

Finally, the last problem that was remaining was the document parser, which is an interface to limit the
applications' DOM access, but it make applications access the DOM really slower than their normal speed.

## 3. Document parser

In the first versions, NightOS was using a document parser (located into the 'doc-parser.js' file),
which was an interface that was limiting a few DOM features. The goal was to make applications unable
to access the entire DOM at the time when the apps were accessing not to a webview but to a part of
the main frame's DOM. Now apps runs into a <webview> but we can't allow the 'window' access because
it would permit applications to access the 'window' object, that permit to get the native Node.js
functions like 'require', 'process'...

So I found the solution at the time NightOS was updated to the 0.2 version : the applications can
access to their entire DOM (using the 'window' module that check their permissions) BUT a property
has been removed : 'defaultView'. This dark and evil document's property returns the 'window' object,
and that was because I

Maybe an issue will be found into this system and I'll have to come back to the document parser, but
for now it's a good news because that significates the applications can run at the same speed that
any other standard application into a browser, and can also use the OS' load balancer to put an higher
priority on the big tasks.



# VM observations and performances fixes

## Observation 1

The 'vm' Node.js module has one big problem : it's VERY slow (about 100 times slower than normal way).
Benchmark example :

```JavaScript
"use strict";
var code = `
// global script scope
function nop() {
};
var i = 1000000; // global script scope
while (i--) {
}
`;

console.time('eval');
eval(code);
console.timeEnd('eval');

var sandbox = {};
var vm = new VM({sandbox});

console.time('vm');
vm.run(code);
console.timeEnd('vm');
```

The result is :

eval:   13.949ms
vm  : 1368.258ms

But there is a way to solve a part of the problem. We'll run the code inside a IIFE :

```JavaScript
"use strict";
var code = `(function(){
// global script scope
function nop() {
};
var i = 1000000; // global script scope
while (i--) {
}})()
`;

console.time('eval');
eval(code);
console.timeEnd('eval');

var sandbox = {};
var vm = new VM({sandbox});

console.time('vm');
vm.run(code);
console.timeEnd('vm');
```

Here is the output :

eval: 4.483ms
vm  : 8.242ms

VM is very slower than standard way, but it's much better than the previous result, right ?
Now we'll have to find a faster way for running VMs.

## Observation 2

Here I found the way to have to greater possible performances. The slow speed was caused by the 'VM2' module which uses proxy. This proxy contains a lot of getters and setters and that's probably why the script was running at a slow speed. By using uniquely the native 'VM' module, we can have the same performances than a normal code (uniquely by using IIFE). Sometimes the VM way is more faster than standard way, sometimes slower, that's because of a code will not always run at the same speed. So we can say that the VM performances are the same than the standard script execution.

```JavaScript
'use strict';
var code = `(function(){
// global script scope
function nop() {
};
var i = 1000000; // global script scope
while (i--) {
  nop(); // access global scope
}})();
`;

console.time('eval');
eval(code);
console.timeEnd('eval');

var vm = require('vm');
var context = vm.createContext();
var script = new vm.Script(code);

console.time('vm');
script.runInContext(context);
console.timeEnd('vm');
```

Here is the result :

eval: 5.223ms
vm  : 5.323ms

Another test :

eval: 7.210ms
vm  : 7.061ms (faster than eval !!)