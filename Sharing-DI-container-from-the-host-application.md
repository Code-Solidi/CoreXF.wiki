Some extensions might require services from either the host application or another extensions to be injected and thus made available to them.

Let's say the service is an implementation of an interface. The interface must be known to both the service producer (in order to correctly implement it) and the service consumer (so as to know what exactly the service provides). And, of course, the service has to be loaded and registered with the host application.

To be more concrete, let the service provide a Date and Time retrieved from the OS. The interface for this service is:

`public interface IDateTimeService
{
    DateTime Get();
}`

In order to make this definition available to all interested parties it has to be in a class library which is itself an extension. Therefore, there must be a class in the library which implements `IExtension`.

This is it when it comes to defining a service.

