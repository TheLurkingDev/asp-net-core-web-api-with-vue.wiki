This implementation uses Serilog.

* Create two Class Library (.NET Core) projects within the solution
* * Contracts
* * LoggerService

Within the main project, add references to both `Contracts` and `LoggerService`.


Within Contracts project, create ILoggerManager
```c#
namespace Contracts
{
    public interface ILoggerManager
    {
        void LogInfo(string message);
        void LogWarning(string message);
        void LogDebug(string message);
        void LogError(string message);
    }
}

```


Add NuGet packages to LoggerService
* Serilog
* Serilog.Sinks.File
* Serilog.Extensions.Logging

In the `LoggerService` project, add a reference to the `Contracts` project.

Add LoggerManager.cs to LoggerService

```c#
using Contracts;
using Serilog;
using System.IO;
using Microsoft.Extensions.Logging;

namespace LoggerService
{
    public class LoggerManager : ILoggerManager
    {        
        private const string logFileName = "\\appLog.txt";
        private string _logFile;

        public LoggerManager()
        {
            _logFile = Path.GetDirectoryName(System.Reflection.Assembly.GetEntryAssembly().Location);
            _logFile += logFileName;
            Log.Logger = new LoggerConfiguration().WriteTo.File(_logFile).CreateLogger();
        }

        public static void AddToLoggerFactory(ILoggerFactory loggerFactory)
        {
            loggerFactory.AddSerilog();
        }
            
        public void LogDebug(string message)
        {
            Log.Logger.Debug(message);
        }

        public void LogError(string message)
        {
            Log.Logger.Error(message);
        }

        public void LogInfo(string message)
        {
            Log.Logger.Information(message);
        }

        public void LogWarning(string message)
        {
            Log.Logger.Warning(message);
        }
    }
}

```



Add ConfigureLoggerService extension method to ServiceExtensions
```c#
public static void ConfigureLoggerService(this IServiceCollection services)
        {
            services.AddSingleton<ILoggerManager, LoggerManager>();
        }
```

Add call to ConfigureLoggerService to ConfigureServices in Startup.cs
```c#
public void ConfigureServices(IServiceCollection services)
        {
            services.ConfigureCORS();

            services.ConfigureIISIntegration();

            services.ConfigureLoggerService();

            services.AddMvc().SetCompatibilityVersion(CompatibilityVersion.Version_2_1);
        }
```


Add LoggerManager to ILoggerFactory in Configure method of Startup.cs. Note that this step may not be necessary.
```c#
public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)
        {            
            loggerFactory.AddConsole(Configuration.GetSection("Logging"));
            
            LoggerManager.AddToLoggerFactory(loggerFactory);
```



