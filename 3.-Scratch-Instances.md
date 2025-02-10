### Scratch Instance Overview

A **ScratchInstance** provides access to essential methods and services that allow you to interact with various internals of Scratch. 

#### Checking Instance Activity

Before using any service or functionality, always check if the instance is active by using the `isActive()` method. This ensures that the instance is not stopped by the global API.

```js
// Check if the ScratchInstance is active
const isActive = myScratchInstance.isActive(); // Returns true if not stopped, otherwise false
```

#### Accessing Services

Scratch Instances provide access to various **Services** that offer specific functionalities. For example, the `CloudService` provides methods to interact with Scratch's cloud.

To access a service, use the `getService()` method, but note that you can also access some services directly via their shorthand (though it may be less clear).

```js
if (myScratchInstance.isActive()) {
    // Access the CloudService via getService
    const cloudService = myScratchInstance.getService("CloudService");

    // Alternatively, access it directly (not recommended for clarity)
    // const cloudService = myScratchInstance.cloud;
}
```

#### List of Available Services:

- **CloudService:** Provides utilities to interact with Scratch's cloud provider.
- **SpriteService:** Provides utilities to interact with sprites in the Scratch project.
- **VariableService:** Provides utilities to interact with variables stored in sprites within the Scratch project.
- **DisablerService:** Provides utilities to bypass Scratch's anti-cheat mechanisms.
- **BlockService:** Provides utilities to modify blocks in the project, allowing you to change the project’s code.
- **InputService:** Provides utilities to interact with keyboard and mouse input within Scratch projects.
- **UserDataService:** Allows you to spoof your username with getter and setter methods.

#### Using Engine Properties

If you need additional functionality that isn't provided by the available services, you can access the **engine** property of the ScratchInstance. This is not a service, but it provides direct access to the underlying Scratch virtual machine and runtime.

```js
// Access the engine properties
const engine = myScratchInstance.engine;
const scratchVm = engine.vm;  // The Scratch Virtual Machine
const scratchRuntime = engine.runtime;  // The runtime of the Scratch project
const scratchBlocks = engine.blocks;  // Access to blocks (less useful for exploits but useful for Scratch Addons clones)
```

### Key Takeaways:
1. **isActive()** ensures your ScratchInstance is running and not stopped before using any services.
2. Services like `CloudService`, `SpriteService`, and others provide specific functionalities, such as interacting with Scratch’s cloud or modifying sprites.
3. Use the **engine** property for lower-level access to Scratch internals if needed.
4. **Clarity:** Avoid using shorthand for services where possible to keep the code clear and maintainable.