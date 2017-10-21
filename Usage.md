# Install
Install-Package ServicesRegistration

# Usage

## Mark Components

To mark components simply put an Service Attribute on the components.
Default DI life time is in _Transient_ mode.

`**[Service]**
    public class TransientComponent
    {
        ...
    }`

To specify a specific life time use the attribute constructor, as follow:
` [Service(ServiceLifetime.Singleton)]
    public class SingletonComponent
    {
        ...
    }`

Register a component as other type of service is simply to specify the Type of the service as follow:
`[Service(ServiceLifetime.Scoped,typeof(IComponent))]
    public class ScopedComponent : IComponent
    {
        ...
    }`

## Startup class
In the startup class you can use the default behavior of the auto services register as follow:

`public void ConfigureServices(IServiceCollection services)
        {
            services.RegisterServices();
        }`

This line of code will scan all the assemblies and the referenced assemblies of the entry point assembly, and search for the marked components.

Other way is to use the option configuration object an override behavior.
`public void ConfigureServices(IServiceCollection services)
        {             
            services.RegisterServices(options => {
                options.IgnoreAssemblies.Add("add here assembly full name to ignore");                
                options.LoadAllAssemblies = false; //for load only specified assemblies in options.AvailableAssemblies
            });            
        }`

* AvailableAssemblies - list of full assembly names to scan for components.
* IgnoreAssemblies - list of full assembly names to ignore.
* LoadAllAssemblies - boolean property to override the default behavior and serach only the specified assembly in the AvailableAssemblies  list.