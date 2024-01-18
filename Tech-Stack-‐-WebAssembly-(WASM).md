[WebAssembly (WASM)](https://webassembly.org/)
---
WebAssembly is an assembly-like language that runs on web applications.
It's a compilation target for low level programming languages like C++ and Rust.

This allows developers to write high performance programs in languages like C++ and to run them on web applications with near-native speeds.

WebAssembly runs alongside JavaScript through the WebAssembly JavaScript API.
The API wraps WebAssembly code in JavaScript functions that can be called normally.

Use Cases
---
In-browser use cases for WASM include:
- Image/Video editing
- Improved performance of toolkits cross-compiled to the Web
- Peer-to-peer applications
- Computer vision

Out-of-browser use cases for WASM include:
- Server-side applications
- Hybrid native apps on mobile devices

Why use WASM?
---
Historically, web applications were primarily written in JavaScript.
JavaScript fulfills many use cases people have on the Web today, but there are computationally-intensive use cases, such as video editing and computer vision, that require the high-performance of low-level languages.
Additionally, large JavaScript apps can be expensive to download, parse and compile, and mobile devices (and other resource-constrained devices) require high-performance applications to provide value to their users.

Using WASM, web developers can use JavaScript to write web apps while using WASM for intensive use cases that require high performance.

How to use WebAssembly
---
There are currently four main ways to use WebAssembly:
1. Writing WebAssembly from scratch
2. Porting a C/C++ application with [Emscripten](https://emscripten.org/)
3. Making a Rust program and targeting WebAssembly as output
4. Writing [AssemblyScript](https://www.assemblyscript.org/) (a TypeScript-like language) and compiling to WebAssembly

##Demonstration - Porting a simple C program with Emscripten

The following is a demonstration on porting a simple C program to WebAssembly using Emscripten.

### Emscripten installation
```bash
git clone https://github.com/emscripten-core/emsdk.git
cd emsdk
git pull
emsdk install latest
```

After installing, open a new terminal in your working folder and run the following command to setup the compiler configuration to the latest SDK
```bash
emsdk activate latest
```

### Sample C program - Hello World
Below is the source code for a sample C program that prints "Hello World!" to the console:
```C
#include <stdio.h>

int main(){
    printf("Hello world!\n");
    return 0;
}
```
Let's create a C file named `hello_world.c` in your working directory and paste the above code into the file.

### Compiling using the [Emscripten Compiler Frontend (emcc)](https://emscripten.org/docs/tools_reference/emcc.html)
Run the following command from your working directory to compile hello_world.c:
```bash
emcc hello_world.c
```

This will produce two outputs:
- a.out.js - JavaScript wrapper
- a.out.wasm - WASM binary

### Sample Webpage (HTML)
Below is the HTML for a sample webpage that loads a.out.js, the wrapper for our WASM:
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hello, WebAssembly!</title>
</head>
<body>
    <script src="a.out.js"></script>
</body>
</html>
```

Note that `a.out.js` is embedded **once** using the [Script element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script).

Hosting this webpage on your local machine will show that "Hello world!" has been printed to the console:
![image](https://github.com/humphd/osd700-winter-2024/assets/78163326/e217f176-8f78-4efb-8f7c-7de7b2a82e90)

### More information
More information can be found on the following web pages:
- https://developer.mozilla.org/en-US/docs/WebAssembly/Concepts - Overview
- https://developer.mozilla.org/en-US/docs/WebAssembly/C_to_wasm - Compiling a C/C++ module to WebAssembly
- https://developer.mozilla.org/en-US/docs/WebAssembly/JavaScript_interface - WebAssembly JavaScript API
- https://webassembly.org/docs/use-cases/ - Use Cases
- https://developer.mozilla.org/en-US/docs/WebAssembly/Using_the_JavaScript_API
