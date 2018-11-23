* Modify the decoration attribute for the action method `GetOwnerById` within `OwnerController`

```c#
[HttpGet("{id}", Name = "OwnerById")]
```

* Modify IOwnerRepository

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
        void CreateOwner(Owner owner);
    }
}
```

* Implement the interface within OwnerRepository

```c#
public void CreateOwner(Owner owner)
        {
            owner.Id = Guid.NewGuid();
            Create(owner);
            Save();
        }
```

* Finally, modify OwnerController

```c#
[HttpPost]
public IActionResult CreateOwner([FromBody]Owner owner)
        {
            try
            {
                if(owner == null)
                {
                    _logger.LogError("Owner object from client is null.");
                    return BadRequest("Owner object is null");
                }

                if(!ModelState.IsValid)
                {
                    _logger.LogError("Invalid owner object sent from client.");
                    return BadRequest("Invalid model object");
                }

                _repository.Owner.CreateOwner(owner);

                return CreatedAtRoute("OwnerById", new { id = owner.Id }, owner);
            }
            catch(Exception ex)
            {
                _logger.LogError($"Something went wrong inside CreateOwner action: {ex.Message}");
                return StatusCode(500, "Internal server error");
            }
        }
```

Notice the owner parameter which comes from the client. You are not collecting it from the Uri but from the request body. Thus the usage of the [FromBody] attribute. Also, the owner object is a complex type and because of that, you have to use [FromBody].

CreatedAtRoute will return a status code 201, which stands for Create. Also, it will populate the body of the response with the new owner object as well as the Location attribute within the response header with the address to retrieve that owner. You need to provide the name of the action, where you can retrieve the created entity.

### Refactoring

* Create a new interface inside Entities project

```c#
using System;

namespace Entities
{
    public interface IEntity
    {
        Guid Id { get; set; }
    }
}
```

* Create a folder called Extensions within the `Entities` project
* Create interface `IEntityExtensions` within the new folder

```c#
namespace Entities.Extensions
{
    public static class IEntityExtensions
    {
         public static bool IsObjectNull(this IEntity entity)
        {
            return entity == null;
        }
    }
}

```

* Modify `Owner`, `OwnerExtended`, and `Account`, to implement the interface.
* Now in the CreateOwner action method replace this code:
```c#
if(owner == null)
```

with this:
```c#
if(owner.IsObjectNull())
```

* Create another extension method within IEntityExtensions
```c#
public static bool IsEmptyObject(this IEntity entity)
        {
            return entity.Id.Equals(Guid.Empty);
        }
```

* In `OwnerController` change this line:
```c#
if(owner.Id == Guid.Empty)
```

with this one
```c#
if(owner.IsEmptyObject())
```


# Handling PUT Request

* Create `OwnerExtensions` within Entities.Extensions

```c#
using Entities.Models;

namespace Entities.Extensions
{
    public static class OwnerExtensions
    {
        public static void Map(this Owner dbOwner, Owner owner)
        {
            dbOwner.Name = owner.Name;
            dbOwner.Address = owner.Address;
            dbOwner.DateOfBirth = owner.DateOfBirth;
        }
    }
}

```

* Edit the `IOwnerRepository` interface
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
        void CreateOwner(Owner owner);
        void UpdateOwner(Owner dbOwner, Owner owner);
    }
}
```

* Modify `OwnerRepository` to add `UpdateOwner` (will need a `using Entties.Extensions`)
```c#
public void UpdateOwner(Owner dbOwner, Owner owner)
        {
            dbOwner.Map(owner);
            Update(dbOwner);
            Save();
        }
```


* Finally, alter `OwnerController`

```c#
[HttpPut("{id}")]
public IActionResult UpdateOwner(Guid id, [FromBody]Owner owner)
        {
            try
            {
                if(owner.IsObjectNull())
                {
                    _logger.LogError("Owner object sent from client is null");
                    return BadRequest("Owner object is null");
                }

                if(!ModelState.IsValid)
                {
                    _logger.LogError("Invalid owner object sent from client");
                    return BadRequest("Invalid model object");
                }

                var dbOwner = _repository.Owner.GetOwnerById(id);
                if(dbOwner.IsEmptyObject())
                {
                    _logger.LogError($"Owner with id: {id} was not found");
                    return NotFound();
                }

                _repository.Owner.UpdateOwner(dbOwner, owner);

                return NoContent();
            }
            catch(Exception ex)
            {
                _logger.LogError($"Error encountered within UpdateOwner action: {ex.Message}");
                return StatusCode(500, "Internal Server Error");
          
```

# Handling a DELETE Request

* Update `IOwnerRepository` in the `Contracts` project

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
        void CreateOwner(Owner owner);
        void UpdateOwner(Owner dbOwner, Owner owner);
        void DeleteOwner(Owner owner);
    }
}

```

* Update OwnerRepository in the Repository project with a `DeleteOwner` methd

```c#
public void DeleteOwner(Owner owner)
        {
            Delete(owner);
            Save();
        }
```

* Add a `DeleteOwner` endpoint to `OwnerController`

```c#
[HttpDelete("{id}")]
        public IActionResult DeleteOwner(Guid id)
        {
            try
            {
                var owner = _repository.Owner.GetOwnerById(id);
                if(owner.IsEmptyObject())
                {
                    _logger.LogError($"Owner with id: {id} was not found");
                    return NotFound();
                }

                _repository.Owner.DeleteOwner(owner);
                return NoContent();
            }
            catch(Exception ex)
            {
                _logger.LogError($"Error encountered within DeleteOwner action: {ex.Message}");
                return StatusCode(500, "Internal Server Error");
            }
        }
```

Presently, if you try to delete an owner that has accounts, you will get a 500 internal server error because we did not allow cascading delete within the database configuration.

To rectify:

* Modify `IAccountRepository`

```c#
using Entities.Models;
using System;
using System.Collections.Generic;

namespace Contracts
{
    public interface IAccountRepository : IRepositoryBase<Account>
    {
        IEnumerable<Account> AccountsByOwner(Guid ownerId);
    }
}

```

* Add `AccountsByOwnwer` method to `AccountRepository`

```c#
public IEnumerable<Account> AccountsByOwner(Guid ownerId)
        {
            return FindByCondition(a => a.OwnerId.Equals(ownerId));
        }
```

* Modify the `DeleteOwner` action in `OwnerController` by adding one more validation prior to deleting the owner

```c#
if(_repository.Account.AccountsByOwner(id).Any())
                {
                    _logger.LogError($"Cannot delete owner with id: {id}. Related accounts must be deleted first.");
                    return BadRequest("Cannot delete owner.");
                }
```
