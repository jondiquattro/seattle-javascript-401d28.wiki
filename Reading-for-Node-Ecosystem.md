Notes for reading:

The reason JavaScript lends well to the devlopment of Node.js is because JS does not have a standard I/O like most other languages, and Node was originally conceived to handle asynchronous programming

Node provides the console I/O functionality that other languages have.

The exit codes are just like C++ process.exit(0) exits with no errors, 1 continues running, anything else is an error.

modules:
I didn't quite understand this part or what they were doing.

npm install:
	When you run npm install if there isn't a package.json file then node will make one and add it to your directory.
	If you run install with a specific package ie npm install jest, then that package will be added to the json file.

fs module:
files system is a module that allows you to use multiple files with js
The most common is readFile
let {readFile} = require("fs");
readFile("file.txt", "utf8", (error, text)=>{if(error) throw error;
console.log("The file contains:", text)})


