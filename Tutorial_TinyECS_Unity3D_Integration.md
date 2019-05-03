# Tutorial 2 "TinyECS integration with Unity3D example"

## Foreword

The following article will show you how is TinyECS integrated into Unity3D engine. The tutorial describes all available tools for integration that simplify your work. You will learn the basic version of typical architecture of games with TinyECS plus Unity3D.

## Prerequisites

You will need at least 2017 version of Visual Studio IDE installed to be able to create a new project. Also you need to download the latest version of the framework from [here](https://github.com/bnoazx005/TinyECS/releases). If you don't know how to create projects with Visual Studio IDE check this [page](https://docs.microsoft.com/en-us/visualstudio/ide/create-new-project?view=vs-2017) out. Be sure that you have installed Unity3D. All things that are explained here were tested using Unity3D 2018.3.0f2, but also should work with newer versions.

**NOTE: Before you'll start to read this tutorial be sure to study the first one.**

## Basic game architecture with TinyECS

You can see basic architecture of a game when TinyECS is used.

![Basic Game Architecture with TinyECS + Unity3D](https://i.imgur.com/MdFEmbc.png)

There are at least two main directions in which all approaches can be separated. The first is MVC like approach and the second one is tight coupled code. Let's consider them in details.

In sake of simplicity we start from the second way of doing things. It's simplier because we don't need to use views on the side of Unity3D, but it's the main disadvantage of the approach. It leads to tight coupling of components of the game. It's up to you to stick to this way or not, but you should have wide range of tools to use so... 

As you already know that ECS approach separates architecture into logic and data sets. How are they used you can learn in [this](https://github.com/bnoazx005/TinyECS/wiki/Tutorial-Hello-World) article. In this time we just add extra code to work with Unity3D's objects. And since we don't want to define separate views we will get access to game object from our systems. Last thing you should know is that TinyECS doesn't provide extra mechanisms to work with GameObject class, therefore you will use standard Unity3D API for that case.

Another (and more proper) approach is to use **TinyECSUnityIntegration** library to simplify integration of TinyECS and Unity3D. Check up the picture above again to better understand the whole idea. Now Unity3D will conversates with TinyECS via events. Everything is still the same, but Unity3d side is updated only when some event has occured on TinyECS side. There are two basic types of views in the adapter's library, they are static views and dynamic views. The first one were designed to use for GameObjects that are created in the editor and the second one should be used when game objects are created dynamically via GameObject.Instantiate method of Unity3D API. You should derive your own views from one of these. This manner is more proper because TinyECS was designed with these ideas in mind.

In next sections we will learn how to create code with TinyECS and Unity3D. And consider both described approaches. Let's create a new Unity3D project (how to do that see [here](https://unity3d.com/ru/learn/tutorials/projects/space-shooter/setting-up-the-project)). 

### Installation guide

Now we need to install TinyECS library. To do that we have to copy **TinyECS.dll** and **TinyECSUnityIntegration.dll** files into _**Assets/Plugins/TinyECS/**_ directory (don't forget to create the directory if it doesn't exist yet). That's it, let's start to code!

## Simple approach

(TODO: not written yet)

## TinyECS approach

Assume that you're already familiar with basics of TinyECS.

## Afterword

By now you know how to use TinyECS for Unity3D's projects. It's the moment when you know enough to start make your games and applications using the framework. Hope that you see that it's so simple and fast to iterate your projects. In next tutorials we will discuss more specific themes and questions.
