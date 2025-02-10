### CloudService Overview

The **CloudService** is one of the most useful services in a ScratchInstance. It allows you to intercept and hook cloud data messages, giving you the ability to monitor or modify communication between the Scratch client and server.

- **Ingoing messages**: When the server sends data to the client.
- **Outgoing messages**: When the client sends data to the server.

However, the CloudService is only effective if you understand how Scratch encodes its cloud data into numbers, as this is essential for interacting with the server.

### MessageType:

The `MessageType` property defines whether you want to intercept client-to-server or server-to-client messages.

```js
cloudService.MessageType.INGOING  // Intercepts messages from server to client
cloudService.MessageType.OUTGOING // Intercepts messages from client to server
```

### Methods:

#### addCloudListener

The `addCloudListener` method adds a listener that responds to any cloud method. Cloud methods correspond to actions like creating, setting, renaming, or deleting a cloud variable.

```js
let messageType = cloudService.MessageType.OUTGOING; // Choose the message direction
let disconnectFunc = cloudService.addCloudListener(messageType, (cloudMessage) => {
    // Access cloud message properties
    // cloudMessage.method // ("create", "set", "rename", "delete")
    // cloudMessage.user   // Username on the cloud server
    // cloudMessage.name   // Variable name
    // cloudMessage.newName // Optional, if renaming the variable
    // cloudMessage.value  // Optional, if setting or creating the variable
});
```

- The listener responds to any cloud method. For example, when Scratch creates, sets, renames, or deletes a variable, the listener triggers.

#### onCloudEvent

The `onCloudEvent` method lets you respond to specific cloud methods, allowing for more granular control. For instance, you can listen for when a variable is set.

```js
let cloudMethod = "set";  // Define the cloud method you want to listen for
let disconnectFunc = cloudService.onCloudEvent(messageType, cloudMethod, (cloudMessage) => {
    cloudMessage.value = 30; // Modify the cloud variable's value when 'set' event occurs
});
```

- This method targets specific cloud methods like `"set"`, `"create"`, etc., allowing you to handle them individually.

#### findProjectId

To retrieve the current project’s ID, use the `findProjectId` method. This is a simple utility that returns the project ID.

```js
let projectId = cloudService.findProjectId();
```

#### cloudVarName

The `cloudVarName` method formats a variable name into the proper format used for cloud variables. This is useful when you want to interact with a cloud variable by name.

```js
let formattedName = cloudService.cloudVarName("My Var");
// Returns: "☁ My Var"
```

#### noCloudDisable

The `noCloudDisable` method disables the cloud editor variable protection, preventing automatic disconnections when entering the editor. This is useful if you need to bypass this limitation.

```js
cloudService.noCloudDisable();
```

#### **EXPERIMENTAL**: setCloudMsgsPerSec

This experimental feature allows you to adjust the number of cloud messages sent per second. Be cautious, as increasing the rate may result in rate limiting.

```js
cloudService.setCloudMsgsPerSec(50);  // Sends 20 messages per second (TW speed)
```

- The default limit is 100 messages per second.
- Setting it to 50 messages per second sends 20 messages per second, which corresponds to the "TW speed."

---

### Key Takeaways:
1. **Message Types:** Use `MessageType.OUTGOING` for client-to-server and `MessageType.INGOING` for server-to-client message interception.
2. **Listeners:** `addCloudListener` responds to any cloud method, while `onCloudEvent` responds to specific methods.
3. **Utility Methods:** Use `findProjectId` for the project ID and `cloudVarName` to format cloud variable names.
4. **Experimental Feature:** Use `setCloudMsgsPerSec` cautiously, as adjusting this can lead to rate limiting.