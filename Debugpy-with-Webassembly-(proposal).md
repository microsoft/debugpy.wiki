This page seeks to describe WebAssembly and how Debugpy might be modified to support debugging CPython running with WebAssembly. It's in the wiki for now as it made it convenient to have a document viewable by everyone.

# Table of Contents

[What is WebAssembly?](#what-is-webassembly)

# What is WebAssembly?

WebAssembly (abbreviated Wasm) is a binary instruction format for a stack-based virtual machine. Wasm is designed as a portable compilation target for programming languages, enabling deployment on the web for client and server applications.

![](https://miro.medium.com/max/700/1*m8tU0itkLd6ssZ3xhZjqsA.png)

source: https://megaease.com/blog/2021/09/17/extend-backend-application-with-webassembly/

# How is webassembly code loaded into the browser?

How does this code:

```c
#include <stdio.h>

int main()
{
    printf("Hello World\n");
    return 0;
}
```

get turned into something like so?

![image](https://user-images.githubusercontent.com/19672699/186993896-6e7b1664-3893-47cd-a5f2-8bdffc1fbd09.png)

## WebAssembly.instantiate

The first step is something called [WebAssembly.instantiate](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/WebAssembly/instantiate).

Javascript code loads the 'wasm' module and calls `WebAssembly.instantiate` (or `WebAssembly.instantiateStreaming`) on it. 

```javascript
const instance = await WebAssembly.instantiate(wasmModule, imports);
```

This call loads the WASM into the web page.

Javascript can now do things like so:

```javascript
instance.export.main();
```

Which would call the 'main' function on the wasm.

## How does the 'print' work though?

When the C code is built, it had dependencies on different libs. WASM externalizes these dependencies by creating an import table. Something like so:

```wasm
  (import "wasi_snapshot_preview1" "proc_exit" (func $wasi_snapshot_preview1.proc_exit (type $t4)))
  (import "wasi_snapshot_preview1" "fd_write" (func $wasi_snapshot_preview1.fd_write (type $t11)))
  (import "wasi_snapshot_preview1" "fd_close" (func $wasi_snapshot_preview1.fd_close (type $t1)))
  (import "wasi_snapshot_preview1" "fd_seek" (func $wasi_snapshot_preview1.fd_seek (type $t12)))
```

This is the list of `imports` required by the simple hello world. 
- `proc_exit` to be called for cleanup
- `fd_write` to write to stdout
- `fd_close` to finish using stdout
- `fd_seek` to seek to the beginning of stdout

## Implementing the imports 

During the instantiate, the javascript code has to provide this 'table' of imports.

Here's an example that gets 'Hello World' to print into the console:

```javascript
        var heapu32;
        var heapu8;
        var stdout = console.log.bind(console);
        var stderr = console.warn.bind(console);
        var streams = ['', '', ''];
        function printChar(stream, curr) {
            var dest = stream === 1 ? stdout : stderr;
            if (curr === 0 || curr === 10) {
                var str = streams[stream];
                dest(str);
                streams[stream] = '';
            } else {
                streams[stream] += String.fromCharCode(curr);
            }
        }
        function _fd_write(fd, iov, iovcnt, pnum) {
            var num = 0;
            for (var i = 0; i < iovcnt; i++) {
                var ptr = heapu32[((iov) >> 2)];
                var len = heapu32[(((iov) + (4)) >> 2)];
                iov += 8;
                for (var j = 0; j < len; j++) {
                    printChar(fd, heapu8[ptr + j]);
                }
                num += len;
            }
            heapu32[((pnum) >> 2)] = num;
            return 0;
        }
        function _fd_close(fd) {
            return 0;
        }
        function _fd_fdstat_get(fd, iov) {
            return 0;
        }
        function _fd_seek(fd, offset, where) {
            return 0;
        }
        function _proc_exit() {
            return 0;
        }
        const imports = {};
        imports.wasi_snapshot_preview1 = {};
        imports.wasi_snapshot_preview1.fd_write = _fd_write;
        imports.wasi_snapshot_preview1.fd_close = _fd_close;
        imports.wasi_snapshot_preview1.fd_fdstat_get = _fd_fdstat_get;
        imports.wasi_snapshot_preview1.fd_seek = _fd_seek;
        imports.wasi_snapshot_preview1.proc_exit = _proc_exit;

        fetch("hello_world_wasi.wasm")
            .then(resp => WebAssembly.instantiateStreaming(resp, imports))
            .then(result => {
                console.log(`Starting wasm`);
                heapu32 = new Uint32Array(result.instance.exports.memory.buffer);
                heapu8 = new Uint8Array(result.instance.exports.memory.buffer);
                result.instance.exports._start();
            })

```

There's some interesting things to note here:

- `fd_write` needs to treat things as pointers to memory, reading one byte at a time. There is no string that's passed through, it's the raw bytes of the data written to stdout. Basically implementing the [writev](https://linux.die.net/man/2/writev) from POSIX.
- The data in `fd_write`, are just pointers to the memory. They're not the actual buffers. Meaning just addresses (offsets) into the C program's heap.
- The `memory` export allows the Javascript code to `read` the heap from the C code.

# Do we have to rewrite all of posix every time?

That depends. There are a number of tools that pregenerate the javascript `glue` code that binds the WASM to something usable in javascript:

|Tool|Pros|Cons|
|----|----|----|
|Emscripten|stuff|stuff|
|wasm-pack|stuff|stuff|
|wasi sdk|stuff|stuff|

# What would CPython generate/need?
# What does Debugpy/pydevd need?
# What does Emscripten provide?
# What does WASI sdk provide?
# Options 
Table of options

## File IO instead of sockets
## Async python loop
## Custom sockets implementation
## Javascript DAP with Py_AddPendingCall
## C wrapper around python with custom imports/exports