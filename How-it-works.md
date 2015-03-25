If you are developing a Portable Class Library, PCL,  based on legacy .NET code, you are likely to encounter types, methods or properties that are available in .NET, but not in the PCL profile you are targeting.

To handle this issue, you could of course edit the legacy source code to use a PCL analog of the missing type, method or property.

However, if you have a large code base, or if the legacy code is still under development and is continuously updated, making the PCL edits could be quite burdensome.

And this is where the *Shim* project can help. The *Shim* library contains dummy or basic implementations of a fair bit of types, methods and properties that are available in .NET but not in specific PCL profiles. By referencing *Shim* from the Portable Class Library you are developing, there is no need to edit the original code when you are faced with for example a type that is not existing in the PCL profile. As long as this type is represented in the *Shim* library, you can keep your code untouched.

A very often occurring example is the presence of the `SerializableAttribute` in .NET legacy code:

    [Serializable]
    public class SomeClass { ...}

`SerializableAttribute` is not available in any PCL profile, but it **is** available in *Shim*. If you reference *Shim* in your PCL project, you do not have to remove the `[Serializable]` decoration from your code. 

In the specific case of `SerializableAttribute` it is just a dummy declaration. There is no binary serialization engine implemented in *Shim*, so binary serialization will not work for example in *Windows 8.1* or *Windows Phone 8 Silverlight* applications. It will, however, still work in .NET and *Xamarin* applications, as is further explained below.

The primary problem that *Shim* is striving to solve is that while some often used types, methods and properties are available in .NET and potentially also a few other platforms, they are not available in a specific Portable Class Library, PCL, profile. 
