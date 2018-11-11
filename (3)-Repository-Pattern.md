* Create a class library project within the solution called Entities
* Install Microsoft.EntityFrameworkCore nuget package
* Create a folder within Entities called Models
* Create the Model classes

### Owner
```c#
using System;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace Entities.Models
{
    [Table("owner")]
    public class Owner
    {
        [Key]
        public Guid OwnerId { get; set; }

        [Required(ErrorMessage = "Name is required")]
        [StringLength(60, ErrorMessage = "Name cannot be longer than 60 characters")]
        public string Name { get; set; }

        [Required(ErrorMessage = "Date of birth is required")]
        public DateTime DateOfBirth { get; set; }

        [Required(ErrorMessage = "Address is required")]
        [StringLength(100, ErrorMessage = "Address cannot be longer than 100 characters")]
        public string Address { get; set; }
    }
}

```

### Account
```c#
using System;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace Entities.Models
{
    [Table("account")]
    public class Account
    {
        [Key]
        public Guid AccountId { get; set; }

        [Required(ErrorMessage = "Date created is required")]
        public DateTime DateCreated { get; set; }

        [Required(ErrorMessage = "Account type is required")]
        public string AccountType { get; set; }

        [Required(ErrorMessage = "Owner Id is required")]
        public Guid OwnerId { get; set; }
    }
}

```

Notice that all properties have the same name as the columns they are mapped to. But you can have the property with the different name than the column it points to, yet still map to each other. Use the[Column] attribute to do this. 

```c#
[Key]
    [Column("AccountId")]
    public Guid Id { get; set; }
```

```c#
[Key]
    [Column("OwnerId")]
    public Guid Id { get; set; }
```

### RepositoryContext
In the root of the Entities project, create RepositoryContext class
```c#
using Entities.Models;
using Microsoft.EntityFrameworkCore;

namespace Entities
{
    public class RepositoryContext : DbContext
    {
        public RepositoryContext(DbContextOptions options)
            :base(options)
        {
        }

        public DbSet<Owner> Owners { get; set; }
        public DbSet<Account> Accounts { get; set; }
    }
}

```

In the AccountOwnerServer main project add Pomelo.EntityFrameworkCore.MySql from NuGet

Add connectionstring to appsettings.json
```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Warning"
    }
  },
  "mysqlconnection": {
    "connectionString": "server=localhost;userid=admin;password=@dm1n71!;database=accountowner"
  },
  "AllowedHosts": "*"
}

```

In the ServiceExtensions class, add the using directives and then add the method ConfigureMySqlContext. This example is for MySql:

```c#
using Microsoft.Extensions.Configuration;
using Microsoft.EntityFrameworkCore;
 
public static void ConfigureMySqlContext(this IServiceCollection services, IConfiguration config)
{
    var connectionString = config["mysqlconnection:connectionString"];
    services.AddDbContext<RepositoryContext>(o => o.UseMySql(connectionString));
}
```

This code is for SQL Server:
```c#
using Microsoft.Extensions.Configuration;
using Microsoft.EntityFrameworkCore;

public static void ConfigureSqlContext(this IServiceCollection services, IConfiguration config)
        {
            var connectionString = config["sqlconnection:connectionString"];
            services.AddDbContext<RepositoryContext>(o => o.UseSqlServer(connectionString));
        }
```


In the Startup class in the ConfigureServices method, add the context service to the IOC right above the services.AddMvc():
```c#
services.ConfigureMySqlContext(Configuration);
```

Create IRepositoryBase within the Contracts project

```c#
using System;
using System.Collections.Generic;
using System.Linq.Expressions;

namespace Contracts
{
    public interface IRepositoryBase<T>
    {
        IEnumerable<T> FindAll();
        IEnumerable<T> FindByCondition(Expression<Func<T, bool>> expression);

        void Create(T entity);
        void Update(T entity);
        void Delete(T entity);
        void Save();
    }
}

```

* Create a new Class Library (.NET Core) project with the name Repository
* Add a reference to the Contracts and Entities projects within the Repository project
* Add a reference to the Repository project from the main project

Note that due to build errors here, I added the Microsoft.EntityFrameworkCore package to the Repository project via NuGet.
Create RepositoryBase.cs class

```c#
using Contracts;
using Entities;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Linq.Expressions;

namespace Repository
{
    public abstract class RepositoryBase<T> : IRepositoryBase<T> where T : class
    {
        protected RepositoryContext RepositoryContext { get; set; }

        public RepositoryBase(RepositoryContext repositoryContext)
        {
            this.RepositoryContext = repositoryContext;
        }

        public void Create(T entity)
        {
            this.RepositoryContext.Set<T>().Add(entity);
        }

        public void Delete(T entity)
        {
            this.RepositoryContext.Set<T>().Remove(entity);
        }

        public IEnumerable<T> FindAll()
        {
            return this.RepositoryContext.Set<T>();
        }

        public IEnumerable<T> FindByCondition(Expression<Func<T, bool>> expression)
        {
            return this.RepositoryContext.Set<T>().Where(expression);
        }

        public void Save()
        {
            this.RepositoryContext.SaveChanges();
        }

        public void Update(T entity)
        {
            this.RepositoryContext.Set<T>().Update(entity);
        }
    }
}

```

Create the interfaces in the Contracts project for the Owner and Account classes.

### IOwnerRepository

```c#
using Entities.Models;

namespace Contracts
{
    public interface IOwnerRepository : IRepositoryBase<Owner>
    {
    }
}

```

### IAccountRepository

```c#
using Entities.Models;

namespace Contracts
{
    public interface IAccountRepository : IRepositoryBase<Account>
    {
    }
}

```


Create the Repository user classes within the Repository project.

### OwnerRepository

```c#
using Entities.Models;
using Contracts;
using Entities;

namespace Repository
{
    public class OwnerRepository : RepositoryBase<Owner>, IOwnerRepository
    {
        public OwnerRepository(RepositoryContext repositoryContext)
            :base(repositoryContext)
        {
        }
    }
}
```

### AccountRepository

```c#
using Contracts;
using Entities;
using Entities.Models;

namespace Repository
{
    public class AccountRepository : RepositoryBase<Account>, IAccountRepository
    {
        public AccountRepository(RepositoryContext repositoryContext)
            :base(repositoryContext)
        {
        }
    }
}
```

# Creating a Repository Wrapper

Create IRepositoryWrapper within the Contracts project.

```c#
namespace Contracts
{
    public interface IRepositoryWrapper
    {
        IOwnerRepository Owner { get; }
        IAccountRepository Account { get; }
    }
}
```

Add RepositoryWrapper to the Repository

### RepositoryWrapper

```c#
using Contracts;
using Entities;

namespace Repository
{
    public class RepositoryWrapper : IRepositoryWrapper
    {
        private RepositoryContext _repoContext;
        private IOwnerRepository _owner;
        private IAccountRepository _account;

        public IOwnerRepository Owner
        {
            get
            {
                if(_owner == null)
                {
                    _owner = new OwnerRepository(_repoContext);
                }

                return _owner;
            }
        }

        public IAccountRepository Account
        {
            get
            {
                if(_account == null)
                {
                    _account = new AccountRepository(_repoContext);
                }

                return _account;
            }
        }

        public RepositoryWrapper(RepositoryContext repositoryContext)
        {
            _repoContext = repositoryContext;
        }
    }
}

```

Upate the ServiceExtensions class in the root project with the following code:

```c#
public static void ConfigureRepositoryWrapper(this IServiceCollection services)
        {
            services.AddScoped<IRepositoryWrapper, RepositoryWrapper>();
        }
```

Update the Startup class in the root project by adding the following line just before `services.AddMvc()`:

```c#
services.ConfigureRepositoryWrapper();
```

Finally, to test the Repository, update ValuesController

```c#
[Route("api/[controller]")]
    [ApiController]
    public class ValuesController : ControllerBase
    {
        private ILoggerManager _logger;
        private IRepositoryWrapper _repoWrapper;

        public ValuesController(ILoggerManager logger, IRepositoryWrapper repositoryWrapper)
        {
            _logger = logger;
            _repoWrapper = repositoryWrapper;
        }
        
        // GET api/values
        [HttpGet]
        public ActionResult<IEnumerable<string>> Get()
        {
            var domesticAccounts = _repoWrapper.Account.FindByCondition(x => x.AccountType.Equals("Domestic"));
            var owners = _repoWrapper.Owner.FindAll();

            _logger.LogInfo("And now we have tested the Repository.");

            return new string[] { "value1", "value2" };
        }
```

This Repository Pattern has been created synchronously but it could be done asynchronously as well. If you want to learn how to do that you can visit [Implementing Async Repository in .NET Core](https://code-maze.com/async-generic-repository-pattern/). 

