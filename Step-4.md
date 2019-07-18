### [[Previous Step|Step 3]]

# [message.ts](https://raw.githubusercontent.com/gunjandatta/sp-banner-2013/master/src/message.ts)

The [gd-sprest](https://gunjandatta.github.io) library has Helper components to make SharePoint development easier.

## Create the Component

The 'Message' component will retrieve the html to display in the banner. This will make the html displayed in the banner configurable by the administrator.

```ts
/**
 * Message
 * Gets the html content to display in the banner.
 */
export const Message = (): PromiseLike<string> => {
    // Return a promise
    return new Promise((resolve, reject) => {
        // Read the file from the static location
        let xhr = new XMLHttpRequest();

        // Create the async request
        xhr.open("GET", "https://dattabase.sharepoint.com/clientsideassets/sp-banner/message.html", true);

        // Add the load event
        xhr.onreadystatechange = () => {
            // Ensure it's complete
            if (xhr.readyState == XMLHttpRequest.DONE) {
                // Resolve the request
                resolve(xhr.responseText);
            }
        }

        // Send the request
        xhr.send();
    });
}
```
_Please note that the url to the message.html file will need to be updated to the target SP library containing the file._

### [[Next Step|Step 5]]