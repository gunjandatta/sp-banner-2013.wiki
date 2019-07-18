### [[Previous Step|Step 4]]

# [cfg.ts](https://raw.githubusercontent.com/gunjandatta/sp-banner-2013/master/src/cfg.ts)

The [gd-sprest](https://gunjandatta.github.io/topics/automation) library has Helper components to make SharePoint development easier.

## Import the Libraries

```
import { Helper } from "gd-sprest";
```

## Create the Configuration

Utilize the intellisense to help build the configuration. The configuration has the ability to create custom actions against the site collection and/or web. We will create a custom action that will be deployed against the site collection. We will use a script block to load the JavaScript file from the root web's library.

```ts
/**
 * Configuration
 */
export const Configuration = Helper.SPConfig({
    CustomActionCfg: {
        Site: [
            {
                Name: "SPBanner",
                Title: "SharePoint Banner",
                Description: "Displays a banner in IE browsers.",
                Location: "ScriptLink",
                Scope: 100000,
                ScriptBlock: 'var s = document.createElement("script"); s.src = "/clientsideassets/sp-banner/sp-banner.js"; document.head.appendChild(s); SP.SOD.executeOrDelayUntilScriptLoaded(function() { var el=document.createElement("div"); document.body.insertBefore(el, document.body.firstChild); SPBanner(el); }, "sp-banner");'
            }
        ]
    }
});
```
_Please note that the url to the ```ScriptBlock``` will need to be updated to the target SP library containing the file._

### [[Next Step|Step 6]]