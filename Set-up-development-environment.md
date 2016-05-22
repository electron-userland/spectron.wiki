This page contains instructions for how to clone Spectron and run the tests

Commands to execute

```bash
git clone git@github.com:electron/spectron.git
cd spectron
npm install
```

This should install all dependencies (if not please open an issue)

To execute the tests run 

```bash
npm test
```

Which should look something like this

```bash
  application loading
    ✓ launches the application (1930ms)
    ✓ passes through args to the launched app (155ms)
    ✓ passes through env to the launched app
    ✓ passes through cwd to the launched app (40ms)
    start()
      ✓ rejects with an error if the application does not exist
      ✓ rejects with an error if ChromeDriver does not start within the specified timeout (364ms)
    stop()
      ✓ quits the application (1051ms)
      ✓ rejects with an error if the application is not running (1050ms)
    restart()
      ✓ restarts the application (1981ms)
      ✓ rejects with an error if the application is not running (1045ms)
    getRenderProcessLogs
      ✓ gets the render process console logs and clears them
    getMainProcessLogs
      ✓ gets the main process console logs and clears them
      ✓ does not include any deprecation warnings
      ✓ clears the logs when the application is stopped (1049ms)
    electron.remote.getGlobal
      ✓ returns the requested global from the main process

  window commands
    ✓ exposes properties on constructor APIs (100ms)
    getWindowCount
      ✓ retrieves the window count
    browserWindow.getBounds()
      ✓ gets the window bounds (86ms)
    browserWindow.setBounds()
      ✓ sets the window bounds (135ms)
    browserWindow.isFocused()
      ✓ returns true when the current window is focused (77ms)
    browserWindow.isVisible()
      ✓ returns true when the window is visible, false otherwise (139ms)
    browserWindow.isDevToolsOpened()
      ✓ returns false when the dev tools are closed (82ms)
    browserWindow.isFullScreen()
      ✓ returns false when the window is not in full screen mode (67ms)
    waitUntilWindowLoaded()
      ✓ waits until the current window is loaded (71ms)
    browserWindow.isMaximized()
      ✓ returns true when the window is maximized, false otherwise (575ms)
    browserWindow.isMinimized()
      ✓ returns true when the window is minimized, false otherwise (719ms)
    webContents.selectAll()
      ✓ selects all the text on the page (110ms)
    webContents.paste()
      ✓ pastes the text into the focused element (254ms)
    browserWindow.isDocumentEdited()
      ✓ returns true when the document is edited (110ms)
    browserWindow.getRepresentedFilename()
      ✓ returns the represented filename (606ms)
    electron.remote.app.getPath()
      ✓ returns the path for the given name (41ms)
    globalShortcut.isRegistered()
      ✓ returns false if the shortcut is not registered (67ms)
    rendererProcess.versions
      ✓ includes the Electron version (113ms)
    electron.screen.getPrimaryDisplay()
      ✓ returns information about the primary display (124ms)
    electron.webFrame.getZoomFactor()
      ✓ returns information about the primary display (53ms)

  example application launch
    ✓ opens a window (364ms)
    when the make larger button is clicked
      ✓ increases the window height and width by 10 pixels (334ms)
    when the make smaller button is clicked
      ✓ decreases the window height and width by 10 pixels (346ms)

  multiple windows
    ✓ launches the application (188ms)

  when nodeIntegration is set to false
    ✓ does not throw an error (51ms)

  requireName option to Application
    ✓ uses the custom require name to load the electron module (241ms)

  <webview> tags
    ✓ allows the web view to be accessed (341ms)


  42 passing (57s)
```