There are some successful Code Generation Tools, e.g. IronSpeed, CodeSmith, Oxygencode, CodeOnTime.

Somebody love them. Somebody simply don't use any tools.

Think why you can't use a Code Generation Tool, e.g. Oxygencode? You might have some reasons.
 1. Asp.Net Web Form only, no WPF, Silverlight, Windows Phone, Windows App Store
 2. learning curb of new designer
 3. not support Linq To Sql and Entity Framework
 4. couldn't reuse code in Asp.Net MVC, WPF, Windows Phone, Windows App Store, etc.
 5. Mystery vendor assemblies
 6. Not a n-Tier architecture
 7. No Ioc/DI
 8. No Web Service available.
 9. New generated code will overwrite existing changed code

nTier On Time has solutions for these cons:
 1. You have [Asp.Net MVC](https://github.com/ntierontime/Log4Net/tree/master/Log4Net/UI/Web/AspNetMvc40Rasor), [WPF](https://github.com/ntierontime/Log4Net/tree/master/Log4Net/UI/MVVMLight/WPF4App), [Silverlight](https://github.com/ntierontime/Log4Net/tree/master/Log4Net/UI/MVVMLight/SL5App), [Windows App Store](https://github.com/ntierontime/Log4Net/tree/master/Log4Net/UI/MVVMLight/WinStoreApp), and [Windows Phone](https://github.com/ntierontime/Log4Net/tree/master/Log4Net/UI/MVVMLight/WP71App).
 2. No designer.
 3. You have [Linq To Sql](https://github.com/ntierontime/Log4Net/tree/master/Log4Net/Core/LinqDAL) and [Entity Framework](https://github.com/ntierontime/Log4Net/tree/master/Log4Net/Core/EntityFrameworkDAL) available.
 4. Cross-platform and Single Codebase, so that Developer can reuse code Asp.Net MVC, WPF, Silverlight, Windows App Store, Windows Phone, esp. XAMLs.
 5. No vendor assemblies. All vendor codes available in Frameworks namespace in source file.
 6. You have a [n-Tier architecture](https://github.com/ntierontime/Log4Net)
 7. You have Ioc/DI for Data Access Layer and Business Logic Layer. 
  - You can switch Data Access Layer, between Entity Framework or Linq To Sql, resolved by a [factory interface](https://github.com/ntierontime/Log4Net/blob/master/Log4Net/Core/DALContracts/DataAccessLayerFactoryContract.cs) with [Entity Framework factory class](https://github.com/ntierontime/Log4Net/blob/master/Log4Net/Core/EntityFrameworkDAL/EFDataAccessLayerFactory.cs) or [Linq To Sql factory class](https://github.com/ntierontime/Log4Net/blob/master/Log4Net/Core/LinqDAL/LinqToSqlDataAccessLayerFactory.cs), which initialized when an application starting, e.g. in [Asp.Net Mvc](https://github.com/ntierontime/Log4Net/blob/master/Log4Net/UI/Web/AspNetMvc40Common/MvcApplication.cs).
  - You can switch Business Logic Layer, between Common Business Logic Layer or Wcf Client, resolved by a [factory interface](https://github.com/ntierontime/Log4Net/blob/master/Log4Net/Core/WcfContracts/IBusinessLogicLayerFactory.cs) with [common Business Logic Layer factory class](https://github.com/ntierontime/Log4Net/blob/master/Log4Net/Core/CommonBLL/BusinessLogicLayerFactory.cs) or [Wcf Client factory class](https://github.com/ntierontime/Log4Net/blob/master/Log4Net/Wcf/WcfClientBLL/WcfClientFactory.cs) which initialized when an application starting, e.g. in [Asp.Net Mvc](https://github.com/ntierontime/Log4Net/blob/master/Log4Net/UI/Web/AspNetMvc40Common/MvcApplication.cs).
 8. [Wcf](https://github.com/ntierontime/Log4Net/tree/master/Log4Net/Wcf/WcfWebApp) and [WebApi](https://github.com/ntierontime/Log4Net/tree/master/Log4Net/UI/Web/AspNetMvc40Controller/ApiControllers) are available. [Wcf C# client](https://github.com/ntierontime/Log4Net/tree/master/Log4Net/Wcf/WcfClientBLL) also available.
 9. You can always add new code, all classes are partial. You can add your code either in new partial class files, or extension methods.