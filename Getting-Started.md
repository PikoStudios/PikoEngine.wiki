# Getting Started

What we will be making today:

![Example](https://media.discordapp.net/attachments/753260535994253413/770323784188035152/unknown.png)

## Importing
Let's Start off by including Piko
```c
#include <PikoEngine/include/Piko.h>
```

## Coding
Let's Now start making the main function
```c
#include <PikoEngine/include/Piko.h>

int main(int argc, char** argv)
{
  
  return 0;
}
```

We are going to get the current Engine Event

`EngineEvent event = pkEngineEvent();`

Next, we need a Game Object

`Game obj = StartGame(event);`

and we will need to update the game:

`UpdateGame(event, obj);`

So now we have:


```c
#include <PikoEngine/include/Piko.h>

int main(int argc, char** argv)
{
  EngineEvent event = pkEngineEvent();
  Game obj = StartGame(event);
  UpdateGame(event, obj);

  return 0;
}
```

## Making a Window
Now we need some code that will make a window

Let's make a new function