### [[Previous Step|Step 7]]

# Demo

Now that we have built the solution, we'll demo it in SharePoint Online. These solutions are designed to work in SP 2013 and SharePoint Online Classic Pages only. For modern pages, you will need to use a SPFx project. Make sure you view the site in "Classic Mode".

## Copy Assets

The custom action's configuration has the ```sp-banner.js``` file in the ```/clientsideassets/sp-banner``` folder. Copy the file to the this folder.

### Message File

Create the ```message.html``` file to store the content to be displayed in the banner. Save this file in the ```/clientsideassets/sp-banner``` folder.

```html
<h6>This message is configurable from this tenant's CDN.</h6>
```

## Install the Solution

### Load the Library

Press F-12 to access the browser's console. Type the following into the console:

```
var s = document.createElement("script"); s.src = "/clientsideassets/sp-banner/sp-banner.js"; document.head.appendChild(s);
```

This will load our library and make the ```SPBanner``` global variable available.

### Installation

Create the custom action by installing the solution.

```
SPBanner.Configuration.install();
```

[[https://github.com/gunjandatta/sp-banner-2013/blob/master/images/installSolution.png|alt=install solution]]

## IE Banner

Since this solution specifically targets IE browsers, make sure you are using IE to view the banner. Refresh the page, and you will see a banner at the top of classic page.

[[https://github.com/gunjandatta/sp-banner-2013/blob/master/images/ie-banner.png|alt=ie banner]]

## Uninstall the solution

To uninstall the solution, simply run the following:

```
SPBanner.Configuration.uninstall();
```

[[https://github.com/gunjandatta/sp-banner-2013/blob/master/images/uninstallSolution.png|alt=uninstall solution]]

## [SPFx IE Banner](https://github.com/gunjandatta/sp-banner/wiki) (Modern Pages)

The [SPFx IE Banner](https://github.com/gunjandatta/sp-banner/wiki) is the next part of this solution that will target the modern pages.