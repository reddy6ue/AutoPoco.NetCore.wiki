# Getting Started
For up-front configuration purposes that will become clear, AutoPoco has the following steps involved in use:
## 1) Configuring a factory
``` CSharp
IGenerationSessionFactory factory = AutoPocoContainer.Configure(x =>
{
    x.Conventions(c =>
    {
        c.UseDefaultConventions();
    });
    x.AddFromAssemblyContainingType<SimpleUser>();
});
```
## 2) Get a session from that factory
``` CSharp
IGenerationSession session = factory.CreateSession();
```
## 3) Create objects
``` CSharp
SimpleUser user = session.Single<SimpleUser>().Get();
List<SimpleUser> users = session.List<SimpleUser>(100).Get();
```
## Further Reading
* Read more about configuration [here](../Configuration) 
* Read more about conventions [here](../Conventions) 
* Read more about factories/sessions [here](../Factories-and-Sessions) 
* Read more about Object Generation [here](../Object-Generation)
