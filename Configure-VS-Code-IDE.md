## Install VS Code

https://code.visualstudio.com/

## Install VS Code Packages

* ESLint
* Prettier - Code formatter
* Flow Language Support
* Babel ES6/ES7

## ESLint Setup

Install Packages
```
$ npm install eslint --save-dev
$ npm install babel-eslint --save-dev
$ npm install eslint -g
```

Start Configuration
```
$ eslint --init
```
![eslint init](https://cdn-images-1.medium.com/max/1600/0*RMPR1vjmB6jsHtHw.png)

Adding Default Rules
```
//.eslintrc default rules
{
    "parser": "babel-eslint",
    "extends": "eslint:recommended",
    "env": {
        "browser": true,
        "node": true,
        "es6": true,
        "mocha": true
    },
    "parserOptions": {
        "sourceType": "module"
    },
    "rules": {
        "indent": [
            "error",
            "tab"
        ],
        "linebreak-style": [
            "error",
            "unix"
        ],
        "quotes": [
            "error",
            "single"
        ],
        "semi": [
            "error",
            "never"
        ],
        "strict": 0,
        "no-unused-vars": "warn"
    }
}
```

Change to Airbnb rules
```
// .eslintrc airbnb rules
{
  "extends": "airbnb"
}
```

The code above will indicate to ESLint to use the rules provided by AirBnB.
How do we get AirBnB’s rules into our project? We install them from npm, of course:

```
npx install-peerdeps --dev eslint-config-airbnb
```

reference
https://github.com/airbnb/javascript/tree/master/packages/eslint-config-airbnb#eslint-config-airbnb-1

## Prettier Setup

We will configure Prettier to format our code based on our ESLint rules.

First we need to install prettier-eslint.

```
$ npm install prettier-eslint --save-dev
```

We want VS Code to format our code using Prettier after saving a file.

Press CMD + , if you’re on a Mac to open your VS Code Workspace Settings then add the following:

```
// Format a file on save. A formatter must be available, the file must not be auto-saved, and editor must not be shutting down.
"editor.formatOnSave": true,
// Enable/disable default JavaScript formatter (For Prettier)
"javascript.format.enable": false,
// Use 'prettier-eslint' instead of 'prettier'. Other settings will only be fallbacks in case they could not be inferred from eslint rules.
"prettier.eslintIntegration": true
```

## Flow Setup

Flow is a static type checker for JavaScript and is included in your project if you use the React Native CLI or create-react-app build configurations.

From your terminal install Flow using Homebrew.
```
$ brew install flow
```

Installing Flow Per Project
```
npm install --save-dev flow-bin
```

Setup Flow
```
$ flow init
$ flow check
```

Open the .babelrc file and add Flow as a preset then add the config “retainLines”: true

Your `.babelrc` file should look like this:

```
{
  "presets": [
    "react-native",
    "flow"
  ],
  "retainLines": true
}
```

Now we want to tell our editor to use Flow from the projects node_modules directory. We also want to disable JavaScript validation for this project only to fix a known issue.

Open the Workspace settings.json file and configure flow to use the NPM package in node_modules.
```
// Format a file on save. A formatter must be available, the file must not be auto-saved, and editor must not be shutting down.
"editor.formatOnSave": true
// Support using flow through your node_modules folder, WARNING: Checking this box is a security risk. When you open a project we will immediately run code contained within it.
"flow.useNPMPackagedFlow": true,
// Enable/disable JavaScript validation. (For Flow)
"javascript.validate.enable": false
// Enable/disable default JavaScript formatter (For Prettier)
"javascript.format.enable": false,
// Use 'prettier-eslint' instead of 'prettier'. Other settings will only be fallbacks in case they could not be inferred from eslint rules.
"prettier.eslintIntegration": true
```

Let’s create some npm scripts for Flow.

Open the `package.json` file and add the following scripts.
```
"flow start": "flow start",
"flow stop": "flow stop",
"flow status": "flow status",
"flow coverage": "flow coverage"
```

run the following terminal command.
```
$ npm run flow start
```
or
```
$ flow start
```

## Reference
https://hackernoon.com/configure-eslint-prettier-and-flow-in-vs-code-for-react-development-c9d95db07213

https://hackernoon.com/how-to-use-eslint-in-node-js-applications-cc4b2298ce55

https://medium.com/@StevenLeiva1/configuring-eslint-on-a-nodejs-app-92903cb21038

https://github.com/facebook/flow/

https://github.com/airbnb/javascript/tree/master/packages/eslint-config-airbnb#eslint-config-airbnb-1