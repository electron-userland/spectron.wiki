This page contains instructions for how to clone Spectron and run the tests from a terminal or an IDE


### 1. Running tests from Terminal (OSX)

Clone repo and install dependencies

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

```
  application loading
    ✓ launches the application (1930ms)
    ✓ passes through args to the launched app (155ms)
    ✓ passes through env to the launched app
    ✓ passes through cwd to the launched app (40ms)
    start()
 
... (more tests execution results)

  <webview> tags
    ✓ allows the web view to be accessed (341ms)


  42 passing (57s)
```

### 2. Running tests from IDE (WebStorm)

- After cloning the repo (using ```git clone git@github.com:electron/spectron.git```) 
- In WebStorm create a new project by opening the spectron folder

![image](https://cloud.githubusercontent.com/assets/656739/15453764/4ed0039e-2019-11e6-9355-f96ce7bcd691.png)

- After installing the dependencies (```npm install``` on WebStorm's terminal window)
- open Run -> Edit Configurations and add a new mocha configuration with these settings (note that is important to not check the 'Include Subdirectories' option)

![image](https://cloud.githubusercontent.com/assets/656739/15453807/f98ab8d2-201a-11e6-8ad7-1168e2d0a6e0.png)

If you do check it, you will get this error:

![image](https://cloud.githubusercontent.com/assets/656739/15453795/866a1212-201a-11e6-9c72-cf663a165e67.png)

- all test should execute ok

![image](https://cloud.githubusercontent.com/assets/656739/15453810/16e2728a-201b-11e6-822e-446f0e0258bb.png)