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


### Refactoring
