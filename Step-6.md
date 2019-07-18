### [[Previous Step|Step 5]]

# [index.ts](https://raw.githubusercontent.com/gunjandatta/sp-banner-2013/master/src/index.ts)

The main source file will create the global variable for this project.

## Import the Project Components

```
import { Helper } from "gd-sprest";
import { Components } from "gd-sprest-bs";
import { Configuration } from "./cfg";
import { Message } from "./message";
```

## Banner Component

```ts
/**
 * SharePoint Banner
 */
const SPBanner = (el: HTMLElement) => {
    // Ensure the element exists
    if (el == null) {
        // Log
        console.error("[SP Banner] The 'el' property was not passed.");
        return;
    }

    // See if this is IE
    if (false || !!document["documentMode"]) {
        // Get the message
        Message().then(message => {
            // Create the alert
            Components.Alert({
                el,
                className: "m-0",
                isDismissible: true,
                content: message,
                type: Components.AlertTypes.Info
            });
        });
    }
}
```

## Global Variable

We will create a global variable that is reference by the custom action. Since we are using the SharePoint Script on Demand (SP.SOD) library, we will need to notify the library that this script has been loaded.

```ts
// Set the configuration
SPBanner["Configuration"] = Configuration;

// Create the global variable
window["SPBanner"] = SPBanner;

// Notify other scripts that this library is loaded
Helper.SP.SOD.notifyScriptLoadedAndExecuteWaitingJobs("sp-banner");
```

### [[Next Step|Step 7]]