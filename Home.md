## Downloads
Get the main IMML specification library from NuGet: http://nuget.org/List/Packages/Imml 

You may also be interested in the Imml.Runtime package which simplifies integration with 3D renderers: https://www.nuget.org/packages/Imml.Runtime/

## Getting Started
At its simplest form, the IMML library is used to read an IMML file into an object representation, like this:

```csharp
    var immlSerialiser = new ImmlSerialiser();
    var document = immlSerialiser.Read<ImmlDocument>(stream);

    foreach (var element in document.Elements)
    {
        //do something with the element
    }
```

It can also be used in the other direction, to write an object model to a string/stream:

```csharp
    var immlDocument = new ImmlDocument();
    var model = new Model();
    var primitive = new Primitive();
    var camera = new Camera();

    primitive.Add(camera);
    model.Add(primitive);
    immlDocument.Add(model);

    using (var fs = new FileStream(@"C:\my.imml", FileMode.Create))
    {
        var immlSerialiser = new ImmlSerialiser();
        immlSerialiser.Write(immlDocument, fs);
    }
```

Custom [IElementFactory](https://github.com/craigomatic/IMML/tree/master/src/Imml/IElementFactory.cs) implementations may be provided to the ImmlSerialiser which alter the objects that are instantiated for each element. 

This allows objects to be created as they are read from the document and resources in your engine to be allocated as soon as that element is known.

```csharp
    var customElementFactory = new CustomElementFactory(); //implementation of IElementFactory
    var immlSerialiser = new ImmlSerialiser(customElementFactory);
    var immlDocument = immlSerialiser.Read<ImmlDocument>(stream);
```

## History
The original implementation of IMML existed within the VastPark platform which ceased being actively developed circa 2012 - VastPark had been making use of IMML as the world description since it was authored in 2007! 

A related project [ImmlPad](http://immlpad.codeplex.com) is a lightweight editor that made scene design simple.

## Screenshots of IMML being rendered
Here are some screenshots of environments that have been described using IMML.

![The atrium, Sponza Palace](http://farm6.static.flickr.com/5154/5882680813_4aa9ce850a_z_d.jpg)

_The atrium, Sponza Palace_

![Fire training demo](http://farm4.static.flickr.com/3605/5809010826_acc1a36330_z_d.jpg)

_Fire training demonstration_

![Architecture, interior visualisation](http://farm6.static.flickr.com/5308/5692497761_f485f8a267_z_d.jpg)

_Architecture, interior visualisation_

![Architecture, exterior visualisation](http://farm6.static.flickr.com/5063/5693067090_ed0d8ebf58_z_d.jpg)

_Architecture, exterior visualisation_

![Flight simulators](http://farm5.static.flickr.com/4091/5057670657_12a9ce2b21_z_d.jpg)

_Flight simulators_

![Urban simulations](http://farm5.static.flickr.com/4042/4583544096_70363fbd3c_z_d.jpg)

_Urban simulations_

![Machinima](http://farm4.static.flickr.com/3183/2935751069_3e351ee446_z_d.jpg?zz=1)

_Machinima_