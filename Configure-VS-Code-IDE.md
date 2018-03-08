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

Adding Rules
```
// .eslintrc
{
  "extends": "airbnb",
  "parser": "babel-eslint"
}
```

The code above will indicate to ESLint to use the rules provided by AirBnB.

How do we get AirBnB’s rules into our project? We install them from npm, of course:

```
npm install --save-dev eslint-config-airbnb eslint-plugin-react
```