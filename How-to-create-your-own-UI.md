# first things first
## Which languages can i use?
well, since the CLI is running a server that any programm running on localhost can connect to, you can use any language, you just have to be able to connect to 127.0.0.1:6001 (localhost on port 6001).

## Which languages are supported?
### currently we support
* c++
### but there is support comming for
* C#
* Java
### and maybe also for
* Python
* Swift
* Flutter

(not necessarily in that order)

## What does support for a language mean?
support for a language means that we provide some code that for example handles the connection to the CLI and just generally does some basic groundwork so you can start out without the frustration that usually comes with doing said groundwork.
if you wanna see what we mean just look at the code in [/BYUI/c++](https://github.com/Leonexxe/projectX_DEV/tree/main/BYUI/c%2B%2B) and you will probably see why we want to spare you that, and now this is just my personal opinion as the author of this page and the author of (as of right now) all of the code in [/BYUI/c++](https://github.com/Leonexxe/projectX_DEV/tree/main/BYUI/c%2B%2B) writing this was a big pain in the a** that i don't want other's to go through.

# What do i need to create my own UI?
This depends entirely on what language you use, you are obviously gonna have to have a PC or atleast a workstation you can connect to remotely and in which you can write code but we are just gonna assume that if you are looking at this wiki that you already have that part sorted out.
now I as the author am just gonna list a bunch of things for a bunch of languages of the top of my head.
### C++
* A Compiler (I would recommend Clang or MSVC but we will get to that part later.)
* The Code In [/BYUI/c++](https://github.com/Leonexxe/projectX_DEV/tree/main/BYUI/c%2B%2B), trust me, you don't wanna do it yourself (but you can if you really want to)
### Python
* Python (who would've guessed)
### Java
* Java (I dont think i need to explain this one)
* You might want the code from [/BYUI/Java](https://github.com/Leonexxe/projectX_DEV/tree/main/BYUI/Java)
### C#
* The Compiler
* You will probably want Microsoft Visual Studio

# How do i get started with creating my own UI?
this is actually pretty straight forward, since the CLI and the official client are not actually both part of projectX.exe but instead are called projectX_CLI.exe and projectX_UI.exe, we can't just call for example the "getINI" function from the CLI because well, we just don't have access to it, the CLI actually runs a server on 127.0.0.1:6001 to which every application running on 127.0.0.1 can connect and get Data through.
For further information on how to interact with the CLI please see the "How to create a mod" page on the wiki.
Now when it comes to making the UI it will be different for every language, for example C# and Java are gonna be pretty straight forward in terms of UI while Python and especially c++ are a big pain to create a UI in.
The official (Desktop) client is written in c++ and we have chosen to use the [wxWidgets Library](https://www.wxwidgets.org/).

# Final words
At the end of the day creating a UI is really just like creating a mod because thats how It is treated by the CLI, the only real difference in making a UI rather than a mod is that you have to find a way to actually... well... make the UI