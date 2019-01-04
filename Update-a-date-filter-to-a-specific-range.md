API: Extensions API\
Difficulty: ⚫⚫⚪⚪\
Requirements: Text editor, Web hosting or local web server

This mini project will show you how to set up an extension that will automatically update a date range filter to a lower bound of one year ago, and an upper bound of right now. Extensions are a way to embed web applications into Tableau dashboards that allow you to extend the features or Tableau and integrate with other applications.

### Set up your environment
In this mini project, we will be utilizing Glitch as our text editor and hosting service.
1. Create your own copy of the starter project by [remixing it](https://glitch.com/edit/#!/remix/quilt-rest). 
2. To keep your project and make all your projects easy to find later click "Sign In" to create an account.
3. Click on the "Show live" link at the top to go to your project page.
4. Copy the URL on that page, it should look something like: `https://quilt-rest.glitch.me/`.
5. Download this empty [manifest file]( https://keshiarose.github.io/Hackathon-Projects/ParameterDate/MyAwesomeExtension.trex). Open it in a text editor like Visual Studio Code or Notepad. Change "YOUR URL HERE" to the URL you copied in the last step and save.

### Start Desktop in debug mode
###### Windows
1. Exit Tableau if it is already running on your computer.
2. Open a Command Prompt window.
3. Start Tableau using the following command. Replace <version> with the version of Tableau you are using (for example, Tableau 2019.1).
```
"C:\Program Files\Tableau\Tableau <version>\bin\tableau.exe" --remote-debugging-port=8696
```
4. Download the ParameterToday workbook
5. In your browser, go to the [debugging homepage](http://localhost:8696). (If you are using Desktop 2018.3 or lower please see instructions [here](https://tableau.github.io/extensions-api/docs/trex_debugging.html#download-the-chromium-browser) to download the Chromium browser for debugging.

###### Mac
1. Open a Terminal window.
2. Start Tableau using the following command. Replace <version> with the version of Tableau you are using (for example,2019.1.app).
```
open /Applications/Tableau\ Desktop\ <version>.app --args --remote-debugging-port=8696
```
3. In your browser, go to the [debugging homepage](http://localhost:8696). (If you are using Desktop 2018.3 or lower please see instructions [here](https://tableau.github.io/extensions-api/docs/trex_debugging.html#download-the-chromium-browser) to download the Chromium browser for debugging.

### Start coding!
1. In the `<head>` of your index.html file add a line to reference the Tableau Extensions API library:
```
<script src="https://cdn.jsdelivr.net/gh/tableau/extensions-api/lib/tableau-extensions-1.latest.js"></script>
```