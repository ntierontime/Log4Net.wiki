There are some successful Code Generation Tools, e.g. IronSpeed, CodeSmith, Oxygencode, CodeOnTime.

Somebody love them. Somebody simply don't use any tools.

Think why you can't use a Code Generation Tool, e.g. Oxygencode? You might have some reasons.
 1. Asp.Net Web Form only, no WPF, Silverlight, Windows Phone, Windows App Store
 2. learning curb of new designer
 3. not support Linq To Sql and Entity Framework
 4. couldn't reuse code in Asp.Net MVC, WPF, Universal Windows Platform, IOs, Android, etc.
 5. Mystery vendor assemblies
 6. Not a n-Tier architecture
 7. No Ioc/DI
 8. No Web Service available.
 9. New generated code will overwrite existing changed code

nTier On Time has solutions for these cons:
 1. You have [Asp.Net Mvc 5, JQuery, KnockoutJs](https://github.com/ntierontime/MSBuildExtensionPack/tree/master/MSBuildExtensionPack/UI/Web/AspNetMvc40Rasor), [WPF 4.5, desktop application on MVVM](https://github.com/ntierontime/MSBuildExtensionPack/tree/master/MSBuildExtensionPack/UI/MVVMLight/WPF4App), [Xamarin.Forms 2.4, Android Mobile App on MVVM](https://github.com/ntierontime/MSBuildExtensionPack/tree/master/MSBuildExtensionPack/UI/MVVMLight/AndroidApp), [Xamarin.Forms 2.4, IOs Mobile App on MVVM](https://github.com/ntierontime/MSBuildExtensionPack/tree/master/MSBuildExtensionPack/UI/MVVMLight/IOSApp), [Xamarin.Forms 2.4, Universal Windows Mobile App on MVVM](https://github.com/ntierontime/MSBuildExtensionPack/tree/master/MSBuildExtensionPack/UI/MVVMLight/UWPApp)
 2. No designer.
 3. You have [Entity Framework 6.1.3. Code First](https://github.com/ntierontime/MSBuildExtensionPack/tree/master/MSBuildExtensionPack/Core/EntityFrameworkDALV6CodeFirst) and [Entity Framework 6.1.3. Model First](https://github.com/ntierontime/MSBuildExtensionPack/tree/master/MSBuildExtensionPack/Core/EntityFrameworkDALV6) available.
 4. Cross-platform and Single Codebase, so that Developer can reuse code in different platforms and applications.
 5. No vendor assemblies. All vendor codes available in Frameworks namespace in source file.
 6. You have a [n-Tier architecture](https://github.com/ntierontime/MSBuildExtensionPack)
 7. You have Ioc/DI for Data Access Layer and Business Logic Layer. 
  - You can switch Data Access Layer, between Entity Framework Code First or Model First, resolved by a [factory interface](https://github.com/ntierontime/MSBuildExtensionPack/blob/master/MSBuildExtensionPack/Core/DALContracts/DataAccessLayerFactoryContract.cs) with [Entity Framework Code First factory class](https://github.com/ntierontime/MSBuildExtensionPack/blob/master/MSBuildExtensionPack/Core/EntityFrameworkDALV6CodeFirst/EFDataAccessLayerFactory.cs) or [Entity Framework Model First factory class](https://github.com/ntierontime/MSBuildExtensionPack/blob/master/MSBuildExtensionPack/Core/EntityFrameworkDALV6/EFDataAccessLayerFactory.cs), which initialized when an application starting, e.g. in [Asp.Net Mvc](https://github.com/ntierontime/MSBuildExtensionPack/blob/master/MSBuildExtensionPack/UI/Web/AspNetMvc40Rasor/Global.asax.cs).
  - You can switch Business Logic Layer, between Common Business Logic Layer or Wcf Client, resolved by a [factory interface](https://github.com/ntierontime/MSBuildExtensionPack/blob/master/MSBuildExtensionPack/Core/WcfContracts/IBusinessLogicLayerFactory.cs) with [common Business Logic Layer factory class](https://github.com/ntierontime/MSBuildExtensionPack/blob/master/MSBuildExtensionPack/Core/CommonBLL/BusinessLogicLayerFactory.cs) or [Wcf Client factory class](https://github.com/ntierontime/MSBuildExtensionPack/blob/master/MSBuildExtensionPack/Wcf/WcfClientBLL/WcfClientFactory.cs) which initialized when an application starting, e.g. in [Asp.Net Mvc]https://github.com/ntierontime/MSBuildExtensionPack/blob/master/MSBuildExtensionPack/UI/Web/AspNetMvc40Rasor/Global.asax.cs).
 8. [Wcf](https://github.com/ntierontime/MSBuildExtensionPack/tree/master/MSBuildExtensionPack/Wcf/WcfWebApp) and [WebApi 2](https://github.com/ntierontime/MSBuildExtensionPack/tree/master/MSBuildExtensionPack/UI/Web/AspNetMvc40ApiController) hosted in [Asp.Net Mvc 5](https://github.com/ntierontime/MSBuildExtensionPack/tree/master/MSBuildExtensionPack/UI/Web/AspNetMvc40Rasor) are available. [Wcf C# client](https://github.com/ntierontime/MSBuildExtensionPack/tree/master/MSBuildExtensionPack/Wcf/WcfClientBLL) also available.
 9. You can always add new code, all classes are partial. You can add your code either in new partial class files, or extension methods.