The database logic will be kept inside the repository classes. Controllers will be responsible for handling requests, model validation and returning responses to the front end.

# Creating the Controller

* Right-click the controllers folder within the main project
* Add New Item -> ASP.NET Core -> Api Controller Class
* Name it OwnerController
* Delete all actions within the class

**Convention based routing** is called that way because it establishes a convention for the URL paths. The first part makes the mapping for the controller name, the second part makes the mapping for the action method and the third part is used for the optional parameter. You can configure this type of routing in the Startup class in the Configure method.

**Attribute routing** uses the attributes to map the routes directly to the action methods inside the controller. Usually, the base route is placed above the controller class, as it is in our Web API controller class. Similarly, for the specific action methods, we create their routes right above them.

* In the IOwnerRepository interface create a definition for the method GetAllOwners

```c#
using Entities.Models;
using System.Collections.Generic;

namespace Contracts
{
    public interface IOwnerRepository : IRepositoryBase<Owner>
    {
        IEnumerable<Owner> GetAllOwners();
    }
}

```

* Implement the IOwnerRepository interface inside the OwnerRepository class

```c#
using Entities.Models;
using Contracts;
using Entities;
using System.Collections.Generic;
using System.Linq;

namespace Repository
{
    public class OwnerRepository : RepositoryBase<Owner>, IOwnerRepository
    {
        public OwnerRepository(RepositoryContext repositoryContext)
            :base(repositoryContext)
        {

        }

        public IEnumerable<Owner> GetAllOwners()
        {
            return FindAll().OrderBy(owner => owner.Name);
        }
    }
}

```

* Modify the OwnerController

```c#
using Contracts;
using Microsoft.AspNetCore.Mvc;
using System;

namespace AccountOwnerServer.Controllers
{
    [Route("api/owner")]
    public class OwnerController : Controller
    {
        private ILoggerManager _logger;
        private IRepositoryWrapper _repository;

        public OwnerController(ILoggerManager logger, IRepositoryWrapper repository)
        {
            _logger = logger;
            _repository = repository;
        }

        [HttpGet]
        public IActionResult GetAllOwners()
        {
            try
            {
                var owners = _repository.Owner.GetAllOwners();

                _logger.LogInfo($"Returned all owners from database.");

                return Ok(owners);
            }

            catch(Exception ex)
            {
                _logger.LogError($"Something went wrong inside GetAllOwners action: {ex.Message}");
                return StatusCode(500, "Internal server error");
            }
        }
    }
}

```

### GetOwnerById HTTP GET Request

* Modify `IOwnerRepository`

```c#
using Entities.Models;
using System;
using System.Collections.Generic;

namespace Contracts
{
    public interface IOwnerRepository : IRepositoryBase<Owner>
    {
        IEnumerable<Owner> GetAllOwners();
        Owner GetOwnerById(Guid ownerId);
    }
}

```

* Implement the new interface member within `OwnerRepository`

```c#
public Owner GetOwnerById(Guid ownerId)
        {
            return FindByCondition(owner => owner.Id.Equals(ownerId)).FirstOrDefault();
        }
```


* Finally, change OwnerController

```c#
[HttpGet("{id}")]
        public IActionResult GetOwnerById(Guid id)
        {
            try
            {
                var owner = _repository.Owner.GetOwnerById(id);

                if(owner == null)
                {
                    _logger.LogError($"Owner with id: {id}, was not found.");
                    return NotFound();
                }
                
                _logger.LogInfo($"Returned owner with id: {id}");
                return Ok(owner);
                
            }
            catch(Exception ex)
            {
                _logger.LogError($"Something went wrong inside the GetOwnerById action: {ex.Message}");
                return StatusCode(500, "Internal server error");
            }
        }
```

### Code Refactoring

To avoid returning null:
* Change GetOwnerById within `OwnerRepository`

```c#
public Owner GetOwnerById(Guid ownerId)
        {
            return FindByCondition(owner => owner.Id.Equals(ownerId))
                .DefaultIfEmpty(new Owner())
                .FirstOrDefault();
        }
```

* Update `OwnerController`

```c#
try
            {
                var owner = _repository.Owner.GetOwnerById(id);

                if(owner.Id == Guid.Empty)
                {
                    _logger.LogError($"Owner with id: {id}, was not found.");
                    return NotFound();
                }
                
                _logger.LogInfo($"Returned owner with id: {id}");
                return Ok(owner);
                
            }
```


### DTO and Owner Details Request

First, create an extended owner model (or DTO) which will help you return the owner with all related accounts to it.

* Create a new folder within the Entities project called `ExtendedModels`
* Create a class called `OwnerExtended`

```c#
using Entities.Models;
using System;
using System.Collections.Generic;

namespace Entities.ExtendedModels
{
    public class OwnerExtended
    {
        public Guid Id { get; set; }
        public string Name { get; set; }
        public DateTime DateOfBirth { get; set; }
        public string Address { get; set; }

        public IEnumerable<Account> Accounts { get; set; }

        public OwnerExtended()
        {

        }

        public OwnerExtended(Owner owner)
        {
            Id = owner.Id;
            Name = owner.Name;
            DateOfBirth = owner.DateOfBirth;
            Address = owner.Address;
        }
    }
}

```

If you need to add some properties to the model class, you can always create extended models as shown above. Notice the property Accounts which will bind all the accounts related to the certain owner. Also, there is a constructor which takes the owner object as the parameter and maps it to all the properties of this class. All you have to do is to bind all accounts related to the owner object using the foreign key.

* Modify IOwnerRepository to `GetOwnerWithDetails`

```c#
using Entities.ExtendedModels;
using Entities.Models;
using System;
using System.Collections.Generic;

namespace Contracts
{
    public interface IOwnerRepository : IRepositoryBase<Owner>
    {
        IEnumerable<Owner> GetAllOwners();
        Owner GetOwnerById(Guid ownerId);
        OwnerExtended GetOwnerWithDetails(Guid ownerId);
    }
}

```

* And modify OwnerRepository

```c#
public OwnerExtended GetOwnerWithDetails(Guid ownerId)
        {
            return new OwnerExtended(GetOwnerById(ownerId))
            {
                Accounts = RepositoryContext.Accounts.Where(account => account.OwnerId == ownerId)
            };
        }
```

* Modify OwnerController

```c#
[HttpGet("{id}/account")]
        public IActionResult GetOwnerWithDetails(Guid id)
        {
            try
            {
                var owner = _repository.Owner.GetOwnerWithDetails(id);

                if(owner.Id == Guid.Empty)
                {
                    _logger.LogError($"Owner with id: {id}, was not found.");
                    return NotFound();
                }

                _logger.LogInfo($"Returned owner details of id: {id}.");
                return Ok(owner);
            }
            catch(Exception ex)
            {
                _logger.LogError($"Something went wrong inside GetOwnerWithDetails action: {ex.Message}");
                return StatusCode(500, "Internal server error");
            }
        }
```



