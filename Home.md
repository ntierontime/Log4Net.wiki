# Visual Studio Log4Net solution for Single Codebase And Cross-Platform.
A demo Visual Studio 2012 Solution for Single Codebase And Cross-Platform with following applications: Asp.Net Mvc, Asp.Net Web Form, WPF, Windows Phone, Windows App Store, Silverlight.

Architecture and coding Details are described in Github wiki:

Starter level Demo: https://github.com/ntierontime/Log4Net/wiki

Intermediate level Demo: https://github.com/ntierontime/MSBuildExtensionPack

All code files, project files, solution files are under **MIT** licence.

nTier On Time is developing a code generator with a Single Codebase solution  for cross-platform systems, which is taking .dbml(Linq To Sql) and/or .edmx(Entity Framework) file as input, generates:

* a full Visual Studio solution with all projects and linked projects for Single Codebase cross-platform systems.
* n-Tier architecture: Data Access Layer, Business Layer, Service Layer and Presentation Layer.
* SOA architecture: WCF to support RESTFul, WebApi to support RESTFul Xml and JSON result.
* UI and Design Pattern Currently Generated:
  - [Asp.Net Mvc on Mvc, JQuery, KnockoutJs](https://github.com/ntierontime/MSBuildExtensionPack/tree/master/MSBuildExtensionPack/UI/Web/AspNetMvc40Rasor)
  - [WPF desktop application on MVVM](https://github.com/ntierontime/MSBuildExtensionPack/tree/master/MSBuildExtensionPack/UI/MVVMLight/WPF4App)
  - [Android Mobile App on MVVM](https://github.com/ntierontime/MSBuildExtensionPack/tree/master/MSBuildExtensionPack/UI/MVVMLight/AndroidApp)
  - [IOs Mobile App on MVVM](https://github.com/ntierontime/MSBuildExtensionPack/tree/master/MSBuildExtensionPack/UI/MVVMLight/IOSApp)
  - [Universal Windows Mobile App on MVVM](https://github.com/ntierontime/MSBuildExtensionPack/tree/master/MSBuildExtensionPack/UI/MVVMLight/UWPApp)
* UI and Design Pattern working in progress:
  - PhoneGap/Cordova with Angular JS, Angular JS UI and Bootstrap on Mvc/Mvw.
  - IOS Native Mobile App on MVVM, Xamarin
  - Android Native Mobile App on MVVM, Xamarin
  - XBOX Application on MVVM
  - Asp.Net Mvc on Mvc, Angular JS, Angular JS UI and Bootstrap
  - Html 5 / Css 3 and Angular JS, Angular JS UI and Bootstrap (Visual Studio .jsproj) 

Visual Studio 2015 + Pro and Windows 10 + Pro are required to build and run all types of UI.
Mandatory Visual Studio Tools you need:
* Nuget: https://www.nuget.org/
* Project Linker: https://visualstudiogallery.msdn.microsoft.com/273dbf44-55a1-4ac6-a1f3-0b9741587b9a
* Target Framework Migrator: https://visualstudiogallery.msdn.microsoft.com/47bded90-80d8-42af-bc35-4736fdd8cd13
