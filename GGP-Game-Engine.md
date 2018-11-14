Welcome to the ggp-game-engine wiki!


## Guidelines for adding Components

There is an implementation of a basic ECS system that uses run-time type identification for componenets. Here is how you can create a new component in compliance with that system:



Create a class that inherits from `BaseComponent<YourComponentName>`

``` C++

namespace ECS
{
    /// <summary>
    /// A test component to make sure that we can use ECS
    /// </summary>
    class TestComponent :
        public BaseComponent<TestComponent>
    {
    public:

        TestComponent( int aData );

        ~TestComponent();

        /// <summary>
        /// A temporary function to make sure that we can access the data
        /// on this component
        /// </summary>
        void TestFunction();

    private:

        int testData = 45;

    };

}

```

Take note that `BaseComponent` is a part of the `ECS` namespace, so if you don't want your component as a part of that namespace you need to accommodate for that. 

That's pretty much it! Implement the rest of your component as you would normally. 

To add this component to a game object then you can just simply say:

``` C++
GameObject* PhysObject = new GameObject( "PhysObject" );
PhysObject->AddComponent<ECS::TestComponent>( 999 );
```

To get a pointer to the component: 

``` C++
ECS::TestComponent* aComp = PhysObject->GetComponentType<ECS::TestComponent>();
```