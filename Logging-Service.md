This implementation uses Serilog.

* Create two class library projects within the solution
* * Contracts
* * LoggerService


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