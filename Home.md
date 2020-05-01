# Welcome to wiki!

## Here is our feature list
### Login in
    ✔️ Login in while IoT Hub connection string
    ✔️ Store multiple connection strings
    ❌ Authenticate through AAD

### Device funcitonalities    
    ✔️ Show list of devices in IoT Hub
    ✔️ Device query by Id, status, and edge
    ✔️ Device CRUD
    ✔️ Device identity
        ✔️ Copy connection string
        ✔️ Generate SAS token
    ✔️ Device twin
        ✔️ View
        ✔️ Edit
    ✔️ Telemetry
        ✔️ Connect to custom event hub
        ✔️ Consumer group
        ✔️ View system property
        ❌ message routing to service bus, storage blob
    ✔️ Direct method
    ✔️ Cloud to device message
    ✔️ Module identity
        ✔️ Module identity list and CRUD
        ✔️ Module identity twin
            ✔️ View
            ❌ Edit
            ❌ Direct method
    ❌ Edge

### Plug and Play: Model resolution <br>
    ✔️ Resolve model definition from local folder
    ✔️ Resolve model definition from model repo
    ✔️ Resolove model definition from connected device
    ✔️ Configure the order to resolve models

### Plug and Play: Model resolution <br>
    ✔️ Resolve model definition from local folder
    ✔️ Resolve model definition from model repo
    ✔️ Resolove model definition from connected device
    ✔️ Configure the order to resolve models

### Plug and Play: Model data visualization
    ✔️ Render model definition retrieved in readonly editor
    ✔️ Render the list of components a PnP device implements
    ✔️ Render the list of readonly properties, writable properties, commands
    ✔️ Render forms for writable properties, commands
        ✔️ Support simple types
        ✔️ Support complex types including enum, object, map
            ❌ map in map (nested map)

### Plug and Play: Device interaction <br>
    ✔️ Populate property (readonly and writable) list with digital twin data
        ✔️ Value validation
    ✔️ Update writable property
        ✔️ Value validation
        ✔️ User friendly form
        ✔️ Copyable json merge data
        ✔️ Show writable property sync status
    ✔️ Invoke command
        ✔️ User friendly form
    ✔️ View telemetry
           ✔️ Show PnP telemetry enriched with model definition and validation
           ✔️ Show raw PnP telemetry
           ✔️ Retrieve telemetry from hub's default event hub endpoint
           ❌ Retrieve telemetry from custom endpoint
               *Note: Custom event hub is only supported in generic telemetry tab not in PnP






Check out this video for a quick e2e [demo](https://youtu.be/Kd60fl-2NEI).