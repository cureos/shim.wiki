Apart from being available as different assemblies for single platform targets, *Shim* also comes in different PCL flavors, namely:

* Profile 328 ("all" targets, .NET 4 based)
* Profile 259 ("all" targets except Silverlight 5, .NET 4.5 based)
* Profile 111 (.NET 4.5, Windows 8, Windows Phone 8.1 and Xamarin)
* Profile 32 (Windows 8.1 and Windows Phone 8.1, a.k.a *Universal*)

Of these versions, only profile 32 contains a full implementation of the declared types, methods and properties. 

The assemblies for the remaining profiles (328, 259 and 111) are only "facades"; these assemblies are only intended to be referenced from other Portable Class Libraries, providing the relevant type declarations. In end-user applications for a specific platform, the *Shim* assemblies for that particular platform should always be referenced.

Now, why are there (currently) three different "facade" PCL assemblies of *Shim*? The answer is, because different PCL profiles support different subsets of .NET.

For example, the `Path` class (in the `System.IO` namespace) is available in the .NET portable subset of profiles 111 and 259, but **not** in profile 328! Therefore, *Shim* for PCL profile 328 declares the `Path` class. If another profile 328 portable class library references this *Shim*  version, it will see **one** declaration of the `System.IO.Path` class. However! If a profile 259 PCL tries to reference the profile 328 *Shim* version, it will see 2 (two!) competing `System.IO.Path` declarations, and there will be a type resolution error.

To workaround this potential collision issue, *Shim* is therefore also available in a PCL profile 259 version, where `System.IO.Path` is declared via indirection, i.e. using the `TypeForwardedTo` attribute.