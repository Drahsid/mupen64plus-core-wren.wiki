# Table of Contents

- [Mupen64Plus-wren Scripting Reference](#mupen64plus-wren-scripting-reference)
  - [What is Wren?](#what-is-wren)
  - [Why Wren?](#why-wren)
  - [What does it look like?](#what-does-it-look-like)
  - [Getting Started](#getting-started)
    - [Writing a Script](#writing-a-script)
    - [Interacting with Mupen64Plus](#interacting-with-mupen64plus)
  - [Available Function Bindings](#available-function-bindings)
    - [Function Descriptions](#function-descriptions)
    - [Useful Links](#useful-links)

# Mupen64Plus-wren Scripting Reference

## What is Wren?
Wren's [git](https://github.com/wren-lang/wren) repository's [readme](https://github.com/wren-lang/wren/blob/master/README.md) reads:
```
Wren is a small, fast, class-based concurrent scripting language
Think Smalltalk in a Lua-sized package with a dash of Erlang and wrapped up in a familiar, modern syntax.
```
You can learn more about Wren on it's [website](http://wren.io/).

## Why Wren?
When I first considered beginning this project, I knew I wanted to choose a language that is young, obscure, and similar to [Lua](https://www.lua.org/), but with classes. There are many options that I considered; based on this criteria, I decided on using Wren. 

## What does it look like?
Wren's [git](https://github.com/wren-lang/wren) repository uses this immediate example:
```dart
System.print("Hello, world!")

class Wren {
  flyTo(city) {
    System.print("Flying to %(city)")
  }
}

var adjectives = Fiber.new {
  ["small", "clean", "fast"].each {|word| Fiber.yield(word) }
}

while (!adjectives.isDone) System.print(adjectives.call())
```

You can learn about Wren's syntax [here](http://wren.io/syntax.html).
You can learn about control flow in Wren [here](http://wren.io/control-flow.html)
You can learn about classes in Wren [here](http://wren.io/classes.html)

## Getting Started
To start, you first need a subdirectory in the `./scripts` directory of your Mupen64Plus install which has the same name as the goodname of your rom. For example, this directory for the 1.0 US version of Ocarina of Time would look like this: `./scripts/Legend of Zelda, The - Ocarina of Time (U) (V1.0) [!]`. Your script should be saved in this directory with the extension `*.wren`. 

### Writing a Script
Once your script is created, you probably want to know how to interact with the emulator. ***Code that calls the functions that allow you to interact with the emulator must be in the mupen class***. The particular methods that you can use will be described later. Here is a basic setup for the Mupen class:

```dart
class mupen {
    static init() {
        System.print("Hello, world!")
    }
    static onTick(framecount) {
        System.print("Hello, tick %(framecount)!")
    }
}
```

Once you run the emulator, as emulation begins, the init function will be called *once*. The init function exists because the mupen class does not construct in the same way that other wren classes do. Following this, after every new frame, the onTick function is called. With this example script, the expected output is 
```
Hello, world!
Hello, tick 1!
Hello, tick 2!
Hello, tick 3!
...
```
###### _Note that scripts run procedurally, so you can run code before the mupen class._

### Interacting with Mupen64Plus
Now that you have a basic script set up, the next natural step is to actually  interact with the emulator. To do this, you need to add the functions from C. Fortunatley, this is very easy: in Wren we have the `foreign` _(learn more [here](http://wren.io/embedding/calling-c-from-wren.html))_ keyword. Simply put, in the **mupen** class, you must add the functions, preceeded by `foreign static`. Using our example, here is what this may look like:

```dart
class mupen {
    foreign static rdramRead8(address)
    foreign static rdramWrite8(address, value)

    static init() {
        System.print("Hello, world!")
    }
    static onTick(framecount) {
        System.print("Hello, tick %(framecount)!")
    }
}
```

That's it!

## Available Function Bindings

| Function Name    | Parameters      | Return Type |
| :--------------- | :-------------- | :---------- |
| getMouseX        |                 | Num         |
| getMouseY        |                 | Num         |
| osdMessage       | msg, corner     | Null        |
| rdramRead16      | address         | Num         |
| rdramRead32      | address         | Num         |
| rdramRead8       | address         | Num         |
| rdramReadBuffer  | address, length | List        |
| rdramReadf32     | address         | Num         |
| rdramWrite16     | address, value  | Null        |
| rdramWrite32     | address, value  | Null        |
| rdramWrite8      | address, value  | Null        |
| rdramWriteBuffer | address, buffer | Null        |
| rdramWritef32    | address, value  | Null        |
| romRead16        | address         | Num         |
| romRead32        | address         | Num         |
| romRead8         | address         | Num         |
| romReadBuffer    | address, length | List        |
| romReadf32       | address         | Num         |
| romWrite16       | address, value  | Null        |
| romWrite32       | address, value  | Null        |
| romWrite8        | address, value  | Null        |
| romWriteBuffer   | address, buffer | Null        |
| romWritef32      | address, value  | Null        |


### Function Descriptions

##### Note for the `address` parameter in read/write methods
The address is shifted by two to represent the real offset in memory, so an address looks like this `0xXX123456`; this means that you can write these values as they look in rdram (ex: `0x80123456`), or as their offset in physical memory (ex: `0x00123456`).

#### getMouseX()
getMouseX returns the horizontal delta of the mouse relative to the game window when the mouse is locked to the game window. Otherwise this returns 0.

#### getMouseY()
getMouseY returns the vertical delta of the mouse relative to the game window when the mouse is locked to the game window. Otherwise this returns 0.

#### osdMessage(String msg, Num corner)
osdMessage pushes a message onto the On-Screen-Display message queue. 
The `msg` parameter is the string to be pushed onto the message queue.
The `corner` parameter is a number that represents the corner in which the osd will display the message, where the acceptable values are

```
0 = Top left
1 = Top center
2 = Top right
3 = Middle left
4 = Center
5 = Middle right
6 = Bottom left
7 = Bottom center
8 = Bottom right
```

### rdramRead16(Num address)
rdramRead16 reads 2 bytes from rdram and returns the value as a Num. 
The `address` parameter is the location that is read. 

### rdramRead32(Num address)
rdramRead32 reads 4 bytes from rdram and returns the value as a Num. 
The `address` parameter is the location that is read. 

### rdramRead8(Num address)
rdramRead8 reads 1 byte from rdram and returns the value as a Num. 
The `address` parameter is the location that is read. 

### rdramReadBuffer(Num address, Num length)
rdramReadBuffer reads bytes from rdram and returns the values as a List. 
The `address` parameter is the location that is read. 
The `length` parameter is the number of bytes that are read into the List that is the return value.

### rdramReadf32(Num address)
rdramReadf32 reads 4 bytes from rdram and returns the value, interpreted as a float, as a Num. 
The `address` parameter is the location that is read. 

### rdramWrite16(Num address, Num value)
rdramWrite16 writes 2 bytes to rdram. 
The `address` parameter is the location that is written to.
The `value` parameter is the data that is written.

### rdramWrite32(Num address, Num value)
rdramWrite32 writes 4 bytes to rdram. 
The `address` parameter is the location that is written to. 
The `value` parameter is the data that is written.

### rdramWrite8(Num address, Num value)
rdramWrite8 writes 1 byte to rdram. 
The `address` parameter is the location that is written to. 
The `value` parameter is the data that is written.

### rdramWriteBuffer(Num address, List buffer)
rdramWriteBuffer writes bytes to rdram.
The `address` parameter is the location that is written to. 
The `buffer` parameter is a list where each index is the data of 1 byte which will be written.

### rdramWritef32(Num address, Num value)
rdramWritef32 writes 4 bytes to rdram, the data written is interpreted as a float.
The `address` parameter is the location that is written to. 
The `value` parameter is the data that is written.

### romRead16(Num address)
romRead16 reads 2 bytes from rom and returns the value as a Num. 
The `address` parameter is the location that is read. 

### romRead32(Num address)
romRead32 reads 4 bytes from rom and returns the value as a Num. 
The `address` parameter is the location that is read. 

### romRead8(Num address)
romRead8 reads 1 byte from rom and returns the value as a Num. 
The `address` parameter is the location that is read. 

### romReadBuffer(Num address, Num length)
romReadBuffer reads bytes from rom and returns the values as a List. 
The `address` parameter is the location that is read. 
The `length` parameter is the number of bytes that are read into the List that is the return value.

### romReadf32(Num address)
romReadf32 reads 4 bytes from rom and returns the value, interpreted as a float, as a Num. 
The `address` parameter is the location that is read. 

### romWrite16(Num address, Num value)
romWrite16 writes 2 bytes to rom. 
The `address` parameter is the location that is written to.
The `value` parameter is the data that is written.

### romWrite32(Num address, Num value)
romWrite32 writes 4 bytes to rom. 
The `address` parameter is the location that is written to. 
The `value` parameter is the data that is written.

### romWrite8(Num address, Num value)
romWrite8 writes 1 byte to rom. 
The `address` parameter is the location that is written to. 
The `value` parameter is the data that is written.

### romWriteBuffer(Num address, List buffer)
romWriteBuffer writes bytes to rom.
The `address` parameter is the location that is written to. 
The `buffer` parameter is a list where each index is the data of 1 byte which will be written.

### romWritef32(Num address, Num value)
romWritef32 writes 4 bytes to rom, the data written is interpreted as a float.
The `address` parameter is the location that is written to. 
The `value` parameter is the data that is written.


### Useful Links
[Wren's Website](http://wren.io/)
[Wren's Github Page](https://github.com/wren-lang/wren)


