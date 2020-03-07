Technical Design Document
======

1. [Choice of Game engine](#gamenegine) 
1. [Code style](#codestyle) 
1. [Platform](#platform) 
1. [Performance Budget](#perfbudged) 
1. [Branch workflow](#branchwflow) 
1. [Software and hardware needed](#snhnd) 
1. [Code reviews](#coderev) 
1. [Code organization overview](#codeorg) 
1. [Version list](#verslist) 
1. [Build delivery method](#builds) 

<a name="gamenegine"/>

Choice of Game engine
------
We will use an own made game engine. We will work with the SDL2, a cross platform development library, which allows us to render graphics, process input events and much more. Some SDL2 libs such as SDL_Mixer or SDL_ttf allow us to work with sound and text fonts too. 

<p align="center">
  <img src="https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/TDD/SDL_Logo.png"  width="200">
</p>

C++ will be used as the main coding language. We will also read from external files such as .xml, .json or binary files for save and loading, map loading, entity info loading and more. 

<p align="center">
  <img src="https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/TDD/Cpp_Logo.png" width="130">
  <img src="https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/TDD/XML_Logo.png" width="130">
  <img src="https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/TDD/JSON_Logo.png" width="130">
</p>

<a name="codestyle"/>

Code style
------
We’ll be working on a team, with multiple people working on the same code, that means that we cannot code “our way” and expect everyone to use time and effort to adapt to us. To avoid wasting other people time, we will follow a set of generic rules while coding, which will keep the code clean and easily understandable for everyone in the team.

The rules are the following:

* No #pragma comment(lib, “xxxx.lib”) to link libraries,  libraries MUST be specified in the external dependencies fields in the project settings on Visual Studio.

```cpp
#pragma comment(lib, “xxxx.lib”) //NO
```

* No functions definitions on .h files, definitions MUST be on .cpp files.
```cpp
//.h
void DoSomething();

//.cpp
void DoSomething()
{
  doSomething = !doSomething;
}
```

* The name associated with #DEFINE macros MUST be in capital letters and in case of any space, we’ll use a “_”.
```cpp
#DEFINE SOME_MACRO_NAME 5
```

* Function names MUST start with a capital letter and MUSTN`T contain ANY spaces or “_” in the function name.
```cpp
void DoSomething();
```

* If and IF statement only contains 1 line of code inside, this MUST be a line under the statement itself, we can`t define an if statement and the code inside it in the same line.
```cpp
//NO
if(true)DoSomething();

//YES
if(true)
{
  DoSomething();
}

```

* We MUST comment functions in the .h file, at least explain in a line what the function does and what the parameters are.
```cpp
//This thing does something 
//bool state sets doSomething state
void DoSomething(bool state);
```

* The names of functions parameters MUST clearly state what they are.
```cpp
//NO
void Test350984023ModeOf();

//Yes
void MovePlayerTo(iPoint position);
```

* The names of variables MUST start with a lower case letter and we MUST ignore any spaces, spaces will be omitted and variables wil be named like this.
```cpp
int someVariable;
```

* Variables MUST be identified with a clear/related name and/or a comment.
```cpp
//No
int test;

//Yes
int someVariable;
```

* When declaring a class, the code inside must follow this rules, constructor and destructor declarations, variable declarations, function declarations.
```cpp
public class SomeClass
{

 SomeClass();
 ~SomeClass();

 int someVariable;

 void Functions();

};
```

Platform
------
As stated before, SDL2 natively supports Windows, Linux, Mac OSX, iOS and Android, but our game is mainly focused to be played on Windows, Linux and Mac OSX. 

<p align="center">
  <img src="https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/TDD/Windows_Logo.png" width="130">
  <img src="https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/TDD/Linux_Logo.png" width="130">
  <img src="https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/TDD/Apple_Logo.png" width="130">
</p>

A port to Android and iOS could be considered in the long run, but is not an option to be considered at the moment.

To run the game, we should have at least a minimum software and hardware requirements: 

Hardware | Recommended requirements | Minimum requirements
------------ | ------------- | -------------
CPU | Intel Core i7-2720QM @ 2.2GHz ( 8 CPUs) | Intel Core i3
GPU | Nvidia 4200M | Integred
RAM | 8 GB | 512 MB
Free disk space | 200 MB | 200 MB
OS | Windows 10 / Linux 5.5.5 / Mac OS X | Windows 7

<a name="perfbudged"/>

Performance Budget
------
The game is expected to run at stable 60fps with computers with the minimum requirements at software and hardware level. 

It is also expected to run at the same FPS across all the platforms. 

The game will have the option to enable or disable VSYNC, which will cap the fps at the monitor’s refresh rate. 

There is also the option to change between screen resolutions to adapt to the player needs.

<a name="branchwflow"/>

Branch workflow
------
The team will work with a feature branching development system:

<p align="center">
  <img src="https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/TDD/branch_workflow.png">
</p>

In this branch workflow, we have 3 branches, all the features and implementations are made externaly of the main branch and are only integrated when they are complete. 

Merge with master branch will only happen when a 0.X milestone is reached, and a new release will be made every time there is a new feature implemented.

Every time we want to develop a new feature, we'll create a new branch and work on that, when the feature is implemented, we'll merge with the development branch and make a release. We can't merge if the code with the new feature is not properly working.

When we got all the features of a milestone implemented in development, we'll merge to master and make a new release of 0.X.


<a name="snhnd"/>

Software and hardware needed
------
* ## __Software__

  - There are some general software used by all the members in the project, like Github, Slack and HacknPlan. 

  <p align="center">
  <img src="https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/TDD/Github_Logo.png" width="130">
  <img src="https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/TDD/Slack_Logo.jpg" width="250">
  <img src="https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/TDD/hnp_logo.png" width="130">
  </p>

  - The software the team needs heavily depends on their role in the team, the software will be structured 
    as following:

  - ### Programming <br> 
    For the code we’ll use Visual Studio Community <br><br>
    <img src="https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/TDD/vs_logo.png" width="100">

   - ### Art and UI <br> 
     Art will use Photoshop, Adobe Illustrator<br>

     <img src="https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/TDD/ps_logo.png" width="100">
     <img src="https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/TDD/ai_logo.png" width="98">


   - ### Design <br> 
     Design will use Tiled for the maps<br>
     <img src="https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/TDD/tiled_logo.png" width="100">

    - ### Sound <br> 
      For the sound we’ll use Audacity<br>
      <img src="https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/TDD/audacity_logo.png" width="100">


    - ### Management and QA <br>
      Managers will use Word for the files and will manage the HacknPlan and Slack pages.<br>
      <img src="https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/TDD/word_logo.png" width="100">


* ## __Hardware__
  - If we talk about hardware, all the team members will need at least a computer (Laptop or PC) to work, 
    in the case of a PC, they will also need a keyboard, a mouse and a screen display.

<a name="coderev"/>

Code reviews
------
When a bug is found, the person who found it has to fill and submit an Excel page like this with the following information:

  <p align="center">
   <img src="https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/TDD/code_reviews.png">
  </p>

The fields that need explanation are the following, the rest can easily be filled without any explanation:

__Bug ID__: Is the name of the file, which will follow the next structure “priority_severity_assignedTo_date”.

__URL__: The url to the last github commit where this bug happens.

__Project build ID__: The ID of the commit on the URL.

This excel page must be exported as PDF and named like the Bug ID section and placed in the desired bug folder defined by the team. This folder will contain all the bug reports for the people programming to solve the most important ones.

<a name="codeorg"/>

Code organization overview
------
The code will be organized in the following way, this UML can be subjected to change while the project evolves:

<p align="center">
  <img src="https://github.com/Misioneros-Studio/Mythology-Parade/blob/master/Wiki_pics/TDD/tdd_code_uml.png">
</p>

<a name="verslist"/>

Version list
------
### 0.1
>Motor of the videogame<br>
>Import all art<br>
>Import all audio<br>
>Economy of the game<br>
### 0.2
>Religions<br>
>Faith System
### 0.3
>Buildings<br>
>Construction mode
### 0.4
>State Machine<br>
>Combat System
### 0.5
>Sound Timming
### 0.6
>Troops System
### 0.7
>Stats
### 0.8
>Skill Tree
### 0.9
>Win System<br>
>Bug Solving<br>
### 1.0
>Polish<br>
>Release<br>

<a name="builds"/>

Build delivery method
------

We'll make a release every time a new feature is properly implemented and fully working. Merge with development branch will only happen when a new feature worked, every merge with development branch will be a new release, and every merge with master branch will happen when a new milestone or pack of features is implemented.

To make the builds we'll start with manually building, but we'll move to CMake or AppVeyor really fast.