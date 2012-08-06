## Downloads
IMML is available in binary form for .NET 3.5, NET 4.0, Windows Phone and WinRT on NuGet: http://nuget.org/List/Packages/IMML

## Getting Started
At its simplest form, the IMML library is used to read an IMML file into an object representation, like this:

    var immlSerialiser = new ImmlSerialiser();
    var document = immlSerialiser.Read<ImmlDocument>(stream);

    foreach (var element in document.Elements)
    {
        //do something with the element
    }

It can also be used in the other direction, to write an object model to a string/stream:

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

*Note: Writing functionality is currently disabled in the Silverlight and Windows Phone libraries until a solution for the missing XmlSchema functionality is found.*

## Reference Implementation
A reference implementation of IMML exists within the VastPark framework. While the IMML project has only recently been put somewhere more visible (it's always been open source), VastPark has been making use of IMML as the world description since it was authored in 2007! 

The Player application is freely available for download and will happily render IMML from a file available either locally or via an HTTP URI. The sample client available within the VastPark public repository can also be used for this purpose.

*Note that at the time of writing, the VastPark implementation is using a derivative library of that on GitHub*. The library on GitHub supercedes that used within VastPark and will replace it in due time.

## Applications using IMML
The list of applications is currently quite small, please let us know if you're using IMML in your project and we'll list it here also.

* [VastPark Framework](http://vastpark.org)
* [ImmlPad](http://immlpad.codeplex.com)
* [MaxIMML](http://www.vastpark.org/projects/vp/wiki/MaxIMML)
* [ColladaToImml](http://www.vastpark.org/projects/vp/wiki/ColladaToIMML)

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