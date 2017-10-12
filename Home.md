# Visual Studio MSBuildExtensionPack solution for Single Codebase And Cross-Platform.
A demo Visual Studio 2015 Solution for Single Codebase And Cross-Platform with following applications: Asp.Net Mvc, Xamarin Mobile App(Android/IOs/UWP), WPF.

Architecture and coding Details are described in Github wiki:
  https://github.com/ntierontime/Log4Net/wiki

Intermediate level Demo: https://github.com/ntierontime/MSBuildExtensionPack

All code files, project files, solution files are under **MIT** licence.

nTier On Time is developing a code generator with a Single Codebase solution  for cross-platform systems, which is taking .dbml(Linq To Sql) generates:

* a full Visual Studio solution with all projects and linked projects for Single Codebase cross-platform systems.
* n-Tier architecture: Data Access Layer, Business Layer, Service Layer and Presentation Layer.
* SOA architecture: WebApi 2, WCF to support RESTFul, to support RESTFul Xml and JSON result.
* Applications and Design Pattern Currently Generated:
  - [Asp.Net Mvc 5, JQuery, KnockoutJs](https://github.com/ntierontime/MSBuildExtensionPack/tree/master/MSBuildExtensionPack/UI/Web/AspNetMvc40Rasor)
  - [WPF 4.5, desktop application on MVVM](https://github.com/ntierontime/MSBuildExtensionPack/tree/master/MSBuildExtensionPack/UI/MVVMLight/WPF4App)
  - [Xamarin.Forms 2.4, Android Mobile App on MVVM](https://github.com/ntierontime/MSBuildExtensionPack/tree/master/MSBuildExtensionPack/UI/MVVMLight/AndroidApp)
  - [Xamarin.Forms 2.4, IOs Mobile App on MVVM](https://github.com/ntierontime/MSBuildExtensionPack/tree/master/MSBuildExtensionPack/UI/MVVMLight/IOSApp)
  - [Xamarin.Forms 2.4, Universal Windows Mobile App on MVVM](https://github.com/ntierontime/MSBuildExtensionPack/tree/master/MSBuildExtensionPack/UI/MVVMLight/UWPApp)
* UI and Design Pattern working in progress:
  - Html 5 / Css 3 and Angular JS, Angular JS UI and Bootstrap (Visual Studio .jsproj) 
  - PhoneGap/Cordova with Angular JS, Angular JS UI and Bootstrap on Mvc/Mvw.
  - XBOX Application on MVVM

Visual Studio 2015 + Pro and Windows 10 + Pro are required to build and run all types of UI.
Mandatory Visual Studio Tools you need:
* Nuget: https://www.nuget.org/
* Project Linker: https://visualstudiogallery.msdn.microsoft.com/273dbf44-55a1-4ac6-a1f3-0b9741587b9a
* Target Framework Migrator: https://visualstudiogallery.msdn.microsoft.com/47bded90-80d8-42af-bc35-4736fdd8cd13
