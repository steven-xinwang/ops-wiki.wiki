## Install VS Code

## Install Packages

* ESLint
```
$ npm install eslint --save-dev
$ npm install babel-eslint --save-dev
$ npm install eslint -g
```

* Prettier JavaScript Formatter
* Flow Language Support
* Babel ES6/ES7

## ESLint Setup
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