# Tutorial 1 "Hello, World!"

## Foreword

In this tutorial you will learn to use the basic concepts of the framework. As usual in programming we'll start from 'Hello, World!' application which uses Entity-Component-System approach for its design.

## Prerequisites

You will need at least 2017 version of Visual Studio IDE installed to be able to create a new project. Also you need to download the latest version of the framework from [here](https://github.com/bnoazx005/TinyECS/releases). If you don't know how to create projects with Visual Studio IDE check this [page](https://docs.microsoft.com/en-us/visualstudio/ide/create-new-project?view=vs-2017) out.

## Step 1. Declare first component

Create a new ***.cs** file and call it **Components.cs**. Add a class declaration into created file like it's shown in listing below. Note that you also need to add reference to **TinyECS** (how to do [that](https://docs.microsoft.com/en-us/visualstudio/ide/how-to-add-or-remove-references-by-using-the-reference-manager?view=vs-2017)).
```csharp
using TinyECS.Interfaces;

public struct THelloWorldComponent: IComponent
{
}
```
That's it! Just 2 lines of code. As you can see we declare a new struct type which is called THelloWorldComponent. We will call all components that have no declared fields **flag-components**. Feel free to choose your own notation if you don't like this one.

## Step 2. Declare first system

Now time to declare a first system. Note that **TinyECS** supports two styles of declaring systems that are functional and object-oriented. We'll consider both ways in this tutorial.

### Step 2.a System manager

Before we start to work with systems we need to consider a concept of a system manager. A system manager is intended to register/unregister systems, activate/deacative and execute them. It describes a list of systems that you need in your application's pipeline. All you need to know for now that's a system manager is a hub of all your systems and you can create as much instances as you wish. You can separate them by some criteria, for instance, per level system manager or something like that.

To create a new instance of **SystemManager** just add the following code
```csharp
// worldContext is an instance of a world's context
ISystemManager systemManager = new SystemManager(worldContext);
```
You can see that it's just a simple plain C# class that can be allocated using **_new_** directive.

The class has methods for registration of systems (**RegisterInitSystem**, **RegisterUpdateSystem** and **RegisterReactiveSystem**), their de-/activation (**ActivateSystem**) and execution (**Init** and **Update**). In order to firstly initialize and then execute all systems we should call **Init** method and then invoke **Update** method within a main loop of an application.
```csharp
//...
systemManager.Init();
//...
while (true) // main loop of application
{
    //...
    systemManager.Update(deltaTime);
    //...
}
//...
```

### Step 2.b The first approach: systems as classes

Let's start from object-oriented approach. There are three main types of systems which are 
* systems that are executed only once and are represented with **IInitSystem** interface;
* systems that are executed every frame and are represented with **IUpdateSystem** interface;
* systems that are executed if action was happened and some condition becomes true, they're represented with **BaseReactiveSystem** class.

We can use any of these for our purposes. Well, create a new file and call it **Systems.cs**. Write down the following code.
```csharp
using System;
using TinyECS.Interfaces;

public class PrintHelloWorldSystem : IInitSystem
{
    public void RegisterItself(ISystemManager systemManager)
    {
        systemManager?.RegisterInitSystem(this);
    }

    public void Init()
    {
        Console.WriteLine("PrintHelloWorldSystem: Hello, World!");
    }
}
```
Congratulations! We've declared first system that will be executed at start of the application and will print desired message. But let's try other variants. Now we will declare a system that will be executed when a new entity with **THelloWorldComponent**'s attached to it.
```csharp
public class ReactivePrintHelloWorldSystem : BaseReactiveSystem
{
    public override bool Filter(IEntity entity)
    {
        return entity.HasComponent<THelloWorldComponent>();
    }

    public override void Update(List<IEntity> entities, float deltaTime)
    {
        Console.WriteLine("ReactivePrintHelloWorldSystem: Hello, World!");
    }
}
```
The class that is declared above implements so called reactive way of logic's execution. **Update** method of **ReactivePrintHelloWorldSystem** is executed only when its **Filter** method returns true.

By now you can have a question 'why do we need to use a lot of supporting code?' And TinyECS has a solution for the problem. It's adapters for lambdas, which we will consider in next section.

### Step 2.c The second approach: systems as functions

For this moment we hope that you understand why lambdas can be so helpful mechanism for implementation of logic. Therefore we will implement the described systems in a new way. You should now that for each type of systems TinyECS provides special adapters that you can use to simplify your code base. The first one is **PureInitSystemAdapter**.
```csharp
systemManager.RegisterInitSystem(new PureInitSystemAdapter(worldContext, (IWorldContext world) =>
{
    Console.WriteLine("RegisterInitSystem: Hello, World!");
}));
```
Voila! Almost a single line of code against more than 5 in previous implementation. In nutshell PureInitSystemAdapter's implementation looks same as we did before, but utilization of lambdas provides to us a flexible way of declaring our systems without any line of extra code. 

The same features work for reactive systems. The code will look like
```csharp
systemManager.RegisterReactiveSystem(new PureReactiveSystemAdapter(worldContext, 
    entity => entity.HasComponent<THelloWorldComponent>(), 
    (world, entities, dt) =>
    {
        Console.WriteLine("PureReactiveSystemAdapter: Hello, World!");
    }));
```
It still looks simpler and cleaner than object-oriented way, but becomes more complex than in case of initializing and updating systems. Assume that you remember that a reactive system needs filtering predicate you can see that we declare two lambdas in case of **PureReactiveSystemAdapter**. The first one is a filter predicate and the second one is an update function.

Now you know how to declare components and systems, register them using SystemManager class. It's time to make the things work in other words bring our systems to life.

## Step 3. Create world's context

The last step is to create a world context which is a universum that contains all entities with their components. You should understand that you don't bound with the only instance of it, you can create as many worlds as you need. For instance, you will keep all entities of a single mini-game within a separate world's context. Following to the main idea of the project which is total simplification we introduce a factory that can create new instances of worlds and hides all dependencies within its implementation. So to create a new instance of world you just need to create a single instance of a factory and then create a new instance like in the code below.
```csharp
// you can create a new world's context either like this
IWorldContext worldContext = new WorldContextFactory().CreateNewWorldInstance();
// or like this
IWorldContextFactory worldFactory = new WorldContextFactory();

for (int i = 0; i < N; ++i)
{
    var world = worldFactory.CreateNewWorldInstance();
    //...
}
```

Using the world context you can create, delete entities, select a subset of them by some criteria and do other things. But now let's focus on our example application. Now we have all its parts and are able to connect them to get the desired result.

Go to **Program.cs** file which now should have empty Main method. Declare a new instance of a world's context and a system manager.
```csharp
IWorldContext worldContext = new WorldContextFactory().CreateNewWorldInstance();

ISystemManager systemManager = new SystemManager(worldContext);
```
We will try all of declared systems in action in order we've created them. The first one is **PrintHelloWorldSystem**. Next one is **ReactiveHelloWorldSystem**. Two last are their duplicates but were implemented in functional way.
```csharp
// register our classes that implement systems
systemManager.RegisterInitSystem(new PrintHelloWorldSystem());
systemManager.RegisterReactiveSystem(new ReactivePrintHelloWorldSystem());

// another way of doing the same things is to use adapters and lambdas instead of classes
systemManager.RegisterInitSystem(new PureInitSystemAdapter(worldContext, (world) =>
{
    // worldContext's variable is available here
    Console.WriteLine("PureInitSystemAdapter: Hello, World!");
}));

systemManager.RegisterReactiveSystem(new PureReactiveSystemAdapter(worldContext, 
    entity => true, 
    (world, entities, dt) =>
    {
        // worldContext's variable is available here
        Console.WriteLine("PureReactiveSystemAdapter: Hello, World!");
    }));
```
After this step we need to call Init() and Update() methods of the system manager to make our systems work.
```csharp
systemManager.Init();

bool isRunning = true;

while (isRunning)
{
    // if we enter something from keyboard we will see 'Hello, World!' from the reactive systems
    if (Console.ReadLine() != string.Empty) 
    {
        uint entityId = worldContext.CreateEntity();

        IEntity entity = worldContext.GetEntityById(entityId);

        entity.AddComponent<THelloWorldComponent>();

        isRunning = false;
    }

    systemManager.Update(0.0f);
}
```
If you'll build the example and run it you should see the following output:
```console
PrintHelloWorldSystem: Hello, World!
PureInitSystemAdapter: Hello, World!
```
If you'll enter some text and press 'Enter' you will able to see next messages:
```console
ReactivePrintHelloWorldSystem: Hello, World!
PureReactiveSystemAdapter: Hello, World!
```

## Afterword

We congratulate you with your first application which was written with TinyECS framework! Now you can proceed to learn it or start to use it in some real project. All sources of this example you can find in Samples directory of this repository.