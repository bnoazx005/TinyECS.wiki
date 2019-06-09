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

Now we need to install TinyECS library. To do that we have to copy **TinyECS.dll** and **TinyECSUnityIntegration.dll** files into _**Assets/Plugins/TinyECS/**_ directory (don't forget to create the directory if it doesn't exist yet). There is another useful library which is **TinyECSUnityIntegrationEditor.dll**, please, be sure you place it right inside _**Editor/**_ directory. That's it, let's start to code!

## Simple approach

It's up to you how to interact or use TinyECS framework. There are two main approaches exist which you can stick to. The first one is simplier and assumes that you will use standard Unity invocations of GameObject.FindX methods to work with views. The second one is espectially designed for integration of TinyECS into the Unity3D workflow. We should start from the first one, because we're already familiar with its separate parts: Unity and TinyECS.

Let's define system that creates some prefab within our empty scene. Firstly we should declare our components that will store input's information. To add components create a new script's file which is called _**Components.cs**_ within newly created directory _**Assets/Scripts/Components**_. They will be called **TClickComponent** and **TClickedComponent**. The first one is just a flag component, but the second stores actual position of a user click.

```csharp
public struct TClickComponent: IComponent
{
}

public struct TClickedComponent: IComponent
{
    public Vector2 mWorldPosition;
}
```

We have data containers, now we need to define their processors. In this case it will be a system which we'll call **InputSystem**. The full source code is presented below. But let's define it step by step from scratch. Declare a new class within _Systems/_ directory and call it as we discussed above. We want to update the information about user's input every frame so we should use **IUpdateSystem** interface to implement a system that will be invoked periodically.

```csharp
public class InputSystem : IUpdateSystem
{
    protected IWorldContext mWorldContext;

    protected IEntity       mClickInfoEntity;

    public InputSystem(IWorldContext worldContext)
    {
        mWorldContext = worldContext;
    }

    public void Update(float deltaTime)
    {
    }
}
```

There are two members of the class which are **mWorldContext** and **mClickInfoEntity**. We're already know what's the purpose of the first, but we need explain why we create an entity here. So we want our entity be unique for the whole context therefore we create it here in system's constructor once and reuse later in Update calls. It will contain information about clicks' positions. Let's add components to it. 

```csharp
public InputSystem(IWorldContext)
{
    mWorldContext = worldContext;

    mClickInfoEntity = mWorldContext.GetEntityById(mWorldContext.CreateEntity("ClickInfoEntity"));

    mClickInfoEntity.AddComponent<TClickComponent>();
}
```
**Advice! Use flag-components when you need to separate some entity from rest of them.**

Now the most interesting part of the system which is Update's implementation. If you have worked with Unity3D before you will see that the code we will write is pretty familiar. The only difference is the way how the problem is solved with ECS pattern. We also need a reference to our camera to transform screen position to world, so the constructor's view is changed to the following

```csharp
protected Camera mMainCamera;

public InputSystem(IWorldContext worldContext, Camera mainCamera)
{
    //...
    mMainCamera = mainCamera;
    //...
```
The code above illustrates another handy principle which is an inversion of control pattern. We don't need know how our rest part of the program is designed we just work with interfaces that comes from the outer environment.

```csharp
public void Update(float deltaTime)
{
    if (Input.GetKeyDown(KeyCode.Mouse0))
    {
        mClickInfoEntity.AddComponent(new TClickedComponent 
            { 
                mWorldPosition = mMainCamera.ScreenToWorldPoint(Input.mousePosition) 
            });
    }
}
```

The code of Update method is pretty simple if a user clicked we add a new component **TClickedComponent** or update existing one with a world position of a click. To convert screen space mouse position into world space we use camera's method **ScreenToWorldPoint**.

The described system is an event generator. Now when we have input events are generated we can start to handle them as we want. Let's spawn some prefabs when a user clicks over the screen. To implement this create a new reactive system and call it **SpawnSystem**, don't forget to inherit the class from **BaseReactiveSystem**. The minimal version of a functioning system looks like this

```csharp
public class SpawnSystem: BaseReactiveSystem
{
    protected IWorldContext mWorldContext;
    
    public SpawnSystem(IWorldContext worldContext)
    {
        mWorldContext = worldContext;
    }

    public override bool Filter(IEntity entity)
    {
        throw new System.NotImplementedException();
    }

    public override void Update(List<IEntity> entities, float deltaTime)
    {
        throw new System.NotImplementedException();
    }
}
```

As you can see there is an additional method which is called **Filter**, the main goal of which is to pass only events that satisfy to some condition. In our case the condition is existance of an information about mouse clicks. So the body of the method will looks like that
```csharp
public override bool Filter(IEntity entity)
{
    return entity.HasComponent<TClickComponent>() && entity.HasComponent<TClickedComponent>();
}
```
In other words we want our entity have both **TClickComponent** and **TClickedComponent**. Remember, if you need to check whether some entity have a component you can use one of overloadings of **HasComponent** method of IEntity interface. Also don't forget that the only limit for the predicate is your imagination.

_And, here we are! The moment of truth where we will see how to work with Unity3D's API from TinyECS framework._ As you know there is a special method within GameObject class which is called **Instantiate**, and which is used to create a new instances of different types of prefabs. In this section we will use only mentioned method, because it's simplest one. Therefore if you're already've got the way it should be done you can skip this paragraph and move right to next section of the tutorial. Before we start to code [create](https://docs.unity3d.com/Manual/CreatingPrefabs.html) some prefab. Let it be a cube, a sphere or anything you want. Next our task is to pass a reference to the prefab into our system. To make things simplier we pass this reference into the constructor of **SpawnSystem**, so let's change it.
```csharp
//...
protected GameObject mPrefab;
    
public SpawnSystem(IWorldContext worldContext, GameObject prefab)
{
    //...
    mPrefab = prefab;
    //...
}
//...
```
Now, when we have all parts together, we can finish our task. Let's define Update's body
```csharp
using UnityEngine;
    //...

    //...
    public override void Update(List<IEntity> entities, float deltaTime)
    {
        for (int i = 0; i < entities.Count; ++i)
        {
             GameObject.Instantiate(mPrefab, entities[i].GetComponent<TClickedComponent>().mWorldPosition, 
                                    Quaternion.identity, null);
        }
    }
    //...
```
In the code above we extract the world position of a user's click and then create a new instance of the prefab at the position via **GameObject.Instantiate** method. That's it! Now you need to create a new instance of ISystemManager and register these systems within it. When you run the game you should be able to create a new objects with clicks. Good job!

Despite you can stick to described approach, it has a big drawback which is a difficult debugging. When you run your sample code and try to instantiate new objects nothing within **WorldContextManager_System** object is changed. But it's state is changed internally. In other words you have no feedback from TinyECS side. To avoid this problem it's better to use an approach that TinyECS suggests for you. And now it's time to learn this! 

## TinyECS approach

In this sub-section we assume that you're already familiar with basics of TinyECS. Please, read all previous articles and sections before you start this one. We'll consider the most interesting part of the framework here. This part links disjoint blocks of logic, which are represented with game logic and views, into a single piece. Let's call it a **mediator**. It's implementation takes a great part of **TinyECSUnity3DIntegration** library, but, of course, there is no a single point, where it's placed, it's just a concept in our case. 

The most part of tiem you will work with views. There are two basic types of views in **TinyECS** which are **static** views and **dynamic** views. You can find detailed explanation of them in "Static and dynamic views" section of this tutorial. For now you should understand that the main task of views is to update GameObjects based on values that outcomes from entities attached to them. In previous part of the tutorial we've tried to create simple application using **GameObject.Instantiate**. This time we will use tools that TinyECS provides. You will be pleasantly surprised how simple that is.

First of all, create a new directory _**Views/**_ within _**Scripts/**_ one. It will be a single place where all our views'll be placed. To create a nwe dynamic view just create a new script and call it **CubeView.cs**. Place the following code there
```csharp
using TinyECS.Interfaces;
using TinyECSUnityIntegration.Impls;

public class CubeView : BaseDynamicView
{
    public override void RegisterSubscriptions(IEventManager eventManager, uint entityId)
    {
    }
}
```
That's it! Of course, this code will grow as you add new features, but the basis will stay the same. Create a new 3D object and attach this script to it. Save it as a new prefab after all. The method you see within **CubeView** body is used for subscriptions to events, we will come back to it later. Now we need to refactor our **SpawnSystem** to make it correctly work with views. Let's create a new system that will do the same job, but works in other way. Call it **ImprovedSpawnSystem**, for instance. You can just copy the previous code and change namings. Let's start to change it. 

The first thing and the main one is the way new objects are created. Previously we've used **GameObject.Instantiate** method to spawn **GameObject** instances, this time it will be a factory that is provided with TinyECS. 
```csharp
//...
protected IGameObjectFactory mFactory;
//...
public ImprovedSpawnSystem(IWorldContext worldContext, GameObject prefab, IGameObjectFactory factory)
{
    //...
    mFactory = factory;
    //...
}
```
And our Update method will be changed like that
```csharp
public override void Update(List<IEntity> entities, float deltaTime)
{
    for (int i = 0; i < entities.Count; ++i)
    {
        mFactory.Spawn(mPrefab, entities[i].GetComponent<TClickedComponent>().mWorldPosition,
                       Quaternion.identity, null);
    }
}

//... Controller.cs
mSystemManager.RegisterReactiveSystem(new ImprovedSpawnSystem(mWorldContext, mPrefab, new GameObjectFactory(mWorldContext)));
mSystemManager.RegisterReactiveSystem(new RegisterViewSystem(mWorldContext));
```
As you can see, we just replaced **GameObject.Instantiate** with equivalent call of **IGameObjectFactory.Spawn**. Also don't forget to replace registration of systems. Everything else stays the same. When you run the project you can see that some additional objects are created as children of **WorldContextManager_System** object with every instance of your prefab. These are representations of entities that are related with views.

The same procedure is appliable for static views except you can't create them in runtime. You can ask "for what do static views exist?" the answer is they are useful when you need to get an access to some object that is statically placed within some scene. In other ECS frameworks it's non-trivial task, but TinyECS hides it with simplistic facade and you don't need to worry about that.

Declare also another view's class which is called **StaticCubeView** that looks like the following
```csharp
using TinyECS.Interfaces;
using TinyECSUnityIntegration.Impls;

public class StaticCubeView: BaseStaticView
{
    public override void RegisterSubscriptions(IEventManager eventManager, uint entityId)
    {
    }
}
```
Create a new cube and attach this script to it and save as a prefab. If you run the game now you could see that a new entity with attached **TViewComponent** was created. This means that you now have an access to statically created objects from your systems.

Now we'll make things trickier. Let's bring some action into the scene. Declare a new component which will mark all rotating objects. A public field **mSpeed** will define a speed with which a cube will be rotated.
```csharp
// Components.cs
public struct TRotatingCubeComponent: IComponent
{
    public float mSpeed;
}
```
Next thing we should do is to define a system that will process our entities with corresponding components. Create a new file **RotatingCubeSystem.cs** within _**Systems/**_ directory. And add the code below into that
```csharp
using System.Collections.Generic;
using TinyECS.Interfaces;
using TinyECSUnityIntegration.Impls;
using UnityEngine;

public class RotatingCubesSystem: IUpdateSystem
{
    protected IWorldContext mWorldContext;

    public RotatingCubesSystem(IWorldContext worldContext)
    {
        mWorldContext = worldContext;
    }

    public void Update(float deltaTime)
    {
        // get all entities with TRotatingCubeComponent component
        List<uint> entities = mWorldContext.GetEntitiesWithAll(typeof(TRotatingCubeComponent));

        IEntity currEntity = null;

        for (int i = 0; i < entities.Count; ++i)
        {
            currEntity = mWorldContext.GetEntityById(entities[i]);

            TViewComponent viewComponent = currEntity.GetComponent<TViewComponent>();

            TRotatingCubeComponent rotatingCubeComponent = currEntity.GetComponent<TRotatingCubeComponent>();

            viewComponent.mView.transform.Rotate(Vector3.up, rotatingCubeComponent.mSpeed); 
        }
    }
}
```
The code above is strongly coupled. This means that we work directly with **GameObject** and we assume that all entities have these ones. Now it's time to modify our views. Add **TRotatingCubeView** component to both static and dynamic views.
```csharp
public override void RegisterSubscriptions(IEventManager eventManager, uint entityId)
{
    IEntity linkedEntity = mWorldContext.GetEntityById(entityId);

    linkedEntity.AddComponent<TRotatingCubeComponent>(new TRotatingCubeComponent { mSpeed = 5.0f });
}
```
If you register **RotatingCubeSystem** within your system manager and run the game you should see rotating cube. And each cube that you will add with left button click also will be rotating. It was straightforward, but inefficient solution. Let's consider decoupled version of code using TinyECS approach. It uses event system to separate views logic from systems. We will need for another one component for this solution, which is **TRotationComponent**.
```csharp
public struct TRotationComponent: IComponent
{
    public Quaternion mRotation;
}
```
The code of the system will be changed like that
```csharp
public void Update(float deltaTime)
{
    // get all entities with TRotatingCubeComponent component
    List<uint> entities = mWorldContext.GetEntitiesWithAll(typeof(TRotatingCubeComponent));

    IEntity currEntity = null;

    for (int i = 0; i < entities.Count; ++i)
    {
        currEntity = mWorldContext.GetEntityById(entities[i]);

        TRotatingCubeComponent rotatingCubeComponent = currEntity.GetComponent<TRotatingCubeComponent>();

        TRotationComponent rotationComponent = currEntity.GetComponent<TRotationComponent>();

        currEntity.AddComponent(new TRotationComponent { mRotation = rotationComponent.mRotation * Quaternion.Euler(0.0f, rotatingCubeComponent.mSpeed, 0.0f) });
    }
}
```
Our views' code will be changed more than the system, we should subcribe to changes of **TRotationComponent** and when it changes we should update our views. So updated code of **StaticCubeView** looks like this
```csharp
using TinyECS.Impls;
using TinyECS.Interfaces;
using TinyECSUnityIntegration.Impls;
using UnityEngine;

public class StaticCubeView: BaseStaticView, IEventListener<TComponentChangedEvent<TRotationComponent>>
{
    public override void RegisterSubscriptions(IEventManager eventManager, uint entityId)
    {
        IEntity linkedEntity = mWorldContext.GetEntityById(entityId);

        linkedEntity.AddComponent(new TRotatingCubeComponent { mSpeed = 5.0f });
        linkedEntity.AddComponent(new TRotationComponent { mRotation = transform.rotation });

        eventManager.Subscribe<TComponentChangedEvent<TRotationComponent>>(this);
    }

    public void OnEvent(TComponentChangedEvent<TRotationComponent> eventData)
    {
        transform.rotation = eventData.mValue.mRotation;
    }
}
```
The same code should be added for the dynamic view. There are two new lines of code that you see for first time. TinyECS uses **IEventManager** for internal intercommunication between parts of the framework. So if you want to get notifications about something you need to subscribe your view to desired event's type. In our case it's **TComponentChangedEvent<TRotationComponent>** type. Another novelty is **OnEvent** method which is invoked when some event has occurred within the framework. You should define overloaded versions of **OnEvent** each time you need to update your view based on some entity's changes.

Considered approach is preffered way of doing things with TinyECS framework. You get decoupled and reusable code of systems and views. This way also makes the design process much easier, but you need time to used to this way of thinking.

## Common part

Now we met with basic concepts which lie in basis of TinyECS. You know two main approaches how to design your codebase when using TinyECS with Unity3D. Now it's time to make the things work. If you've read the first tutorial you're already familiar with an idea of controller, main managers and etc. Let me remind that there are two main blocks should exist in minimal ECS application these are a world's context and a manager of systems. Both of them form an application controller. And, of course, the framework provides everything to implement this. So let's get our hands dirty!

First of all, we'll define our controller's script which is an entry point of the application. Create a new script _**Controller.cs**_ and place it somewhere in _**Scripts**_ directory, declare a new private method Awake where we'll create all the stuff. Also declare two members of ISystemManager and IWorldContext types, these are our system manager and world's context.

```csharp
using UnityEngine;
using TinyECS.Impls;
using TinyECS.Interfaces;
using TinyECSUnityIntegration.Impls;

public class Controller: MonoBehaviour
{
    protected IWorldContext  mWorldContext;

    protected ISystemManager mSystemManager;

    private void Awake()
    {
    }
}
```

We should create a new instance of these objects. To create a new instance of IWorldContext you need to use a factory. This function is implemented with all types that provide IWorldContextFactory interface. Place the following code within _Awake_ method.
```csharp
mWorldContext = new WorldContextFactory().CreateNewWorldInstance();
```
If you want to create more than one context you can store a reference to WorldContextFactory object and reuse it in later invocations to prevent extra allocations of memory.

Next step is to create an instance of a system manager. It has no special factory, so you can create it's instance using its _new_ operator like this
```csharp
mSystemManager = new SystemManager(mWorldContext);
```
Now we have the minimal template for our future projects. You can attach _**Controller.cs**_ script to a newly created GameObject and run the game. If everything went ok you shouldn't see any error. Before we make it more complex we'll enable an integration with Unity3D. This feature enables additional output while the game is running within the editor, you can observe any entity that exist during runtime, check systems and etc. All the things work automagically, the only problem for you is don't forget to add two extra lines of code within your controller (right after initialisation lines).
```csharp
//...
private void Awake()
{
    mWorldContext = new WorldContextFactory().CreateNewWorldInstance();

    mSystemManager = new SystemManager(mWorldContext);

    WorldContextsManagerUtils.CreateWorldContextManager(mWorldContext, "WorldContextManager_System");
    SystemManagerObserverUtils.CreateSystemManagerObserver(mSystemManager, "SystemManagerObserver_System");
}
//...
```

Last step is to bring a life into the system manager. Let's add invocations of its **Init** and **Update** methods.
```csharp
private void Awake()
{
    //... 
    mSystemManager.Init();
}

private void Update()
{
    mSystemManager.Update(Time.deltaTime);
}
```

Now if you run the example you see that two additional GameObject are created. You may learn them if you want, but for now they're not integresting for us.

```csharp
using UnityEngine;
using TinyECS.Impls;
using TinyECS.Interfaces;
using TinyECSUnityIntegration.Impls;


public class Controller: MonoBehaviour
{
    protected IWorldContext  mWorldContext;

    protected ISystemManager mSystemManager;

    private void Awake()
    {
        mWorldContext = new WorldContextFactory().CreateNewWorldInstance();

        mSystemManager = new SystemManager(mWorldContext);

        WorldContextsManagerUtils.CreateWorldContextManager(mWorldContext, "WorldContextManager_System");
        SystemManagerObserverUtils.CreateSystemManagerObserver(mSystemManager, "SystemManagerObserver_System");

        mSystemManager.Init();
    }

    private void Update()
    {
        mSystemManager.Update(Time.deltaTime);
    }
}
```

**Advice! Instead of creating the same code every time you start a new project the better solution to use our preset that you can find within _**Samples/**_ directory and which is called **TinyECSUnity3DTemplate**.**

Last two changes are to add a reference to the prefab and register our systems within the system manager. So let's add an extra public field for our Controller class. And before our system manager will initialize all systems add registration of them.

```csharp
public class Controller: MonoBehaviour
{
    //...
    public GameObject mPrefab;
    //...

    protected void Awake()
    {
        //...
        
        // register our systems here
        mSystemManager.RegisterUpdateSystem(new InputSystem(mWorldContext, Camera.main));
        mSystemManager.RegisterReactiveSystem(new SpawnSystem(mWorldContext, mPrefab));        

        mSystemManager.Init();
    }
    //...
}
```

Now change a type of a camera to 'orthographic', specify created prefab to the field of Controller script and run the project. Now everything should work. If something goes wrong you always can compare your project with corresponding sample project within _**Samples/**_ directory. **Also change default order of scripts' execution for _**Controller.cs**_ to make it executed before any other script.**

### Static and dynamic views

**TinyECSUnityIntegration** library introduces a concept of so called views which should be familiar for programmers who know MVC like design pattern. In nutshell it means that we separate architecture of our program into three main blocks: a model, a view and a controller. In case of **TinyECS** both a model and a controller are represented with components and systems. TinyECS was designed with an idea that we don't bound users in use cases of the framework so we don't provide integration mechanisms within the framework but do it as the additional library. In other words **TinyECSUnityIntegration** is last part of that puzzle that provides views' representations.

From the previous part we know now that a view is responsible for displaying some data to an end-user. In the case of Unity3D a view is a GameObject with attached components that tell how the object should be drawn. Last thing should be considered is what are static and dynamic words meant in composition with a view term? They simply mean a relation to a type of their creation within Unity3D. Or in other words how they are created in editor (_statically_) or in runtime during a core gameplay (_dynamically_, using GameObject.Instantiate).

Now when we know the difference between both types we can start to examine them more detailed. We begin our studies from the most intensively used one which is a static view. There are a lot of examples and cases when you need to interact with some part of an environment of some scene which was created in an editor. That's the weak part of many ECS frameworks! They provide us great tool, but it has poor integration into our usual pipeline. For instance, Entitas provides kind of views pipeline, but it doesn't define the typical workflow, you should invent it by yourself instead. As a developer I really love Entitas it's really great ECS solution, but in the case of work with GameObjects it becomes too tricky for me. So I suggest my own solution for this part which is another ECS framework with its library for simple Unity3D integration.
The way static views works is the same as it's implemented in Entitas, but it's represented as well-defined pipeline. With the library you know have two base classes which are **BaseStaticView** and **BaseDynamicView**. The pipeline is the same for both types of views and looks like the following:
1. Design your architecture.
2. Define which views will be created in the editor and which ones in runtime.
3. Create classes for each view and be sure they inherit one of the classes either **StaticBaseView** or **DynamicBaseView**.
4. Implement all events handlers that a view will receive.
5. Remember that now you can access to views from your systems via TViewComponent.

(TODO: finish the section)

## Afterword

By now you know how to use TinyECS for Unity3D's projects. It's the moment when you know enough to start make your games and applications using the framework. Hope that you see that it's so simple and fast to iterate your projects. In next tutorials we will discuss more specific themes and questions.
