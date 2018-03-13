# Simple Node App

## Setup Babel

Now install babel
```
npm install --save-dev babel-cli babel-preset-env babel-preset-stage-0
```
Create a file .babelrc
```
{
  "presets": ["env", "stage-0"]
}
```
Edit package.json to add a "start" script
```
...
"scripts": {
    "start": "babel-node server.js",
    "test": "mocha --watch --require babel-core/register"
  },
...
```
Now run our app
```
npm start
```
It should display something like
```
> babel-node server.js
```

## Add nodemon

We will add nodemon so that it will automatically reload the app on everychange
```
npm install --save-dev nodemon
```
Now we will update the start script in package.json
```
"start": "nodemon --exec babel-node server.js"
```
Start it again
```
npm start
```
And you should see something like
```
$ nodemon --exec babel-node server.js
[nodemon] 1.17.1
[nodemon] to restart at any time, enter `rs`
[nodemon] watching: *.*
[nodemon] starting `babel-node server.js`
Listening on port 5000
```
Try editing the .js files, and it should live reload the changes

## Add eslint

We will add an static code analyser (aka linter). We will use eslint
```
npm install --save-dev babel-eslint eslint eslint-config-airbnb-base eslint-plugin-import eslint-plugin-react
```
Now we will create a file named .eslintrc to configure it
```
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
		"indent": ["error", "tab"],
		"linebreak-style": ["error", "unix"],
		"quotes": ["error", "single"],
		"semi": ["error", "never"],
		"strict": 0,
		"no-unused-vars": "off",
		"no-console": "off"
	}
}
```
This config extends airbnb base preset. It also has 3 rules customized (avoid checking max line length and avoid requiring semicolon for all lines)

Lets add a new script to package.json to run this
```
"lint": "eslint"
```
Now you can run the linter like this
```
npm run lint server.js
```

## Testing

We will now setup the testing framework to start testing right away.
```
npm install mocha chai --save-dev
```

Create the test folder and a sample test
```
mkdir test
vi test/hello_spec.js
```
With the following content
``` javascript
import chai from 'chai'
const expect = chai.expect

import hello from '../index'

describe('hello', () => {

  it('should return a greeting to the parameter', () => {
    const greeting = hello('world')
    expect(greeting).to.be.equal('Hello world!')
  })

})
```
And update index.js
``` javascript
const helloWorld = (to) => 'Hello ' + to + '!'

export default helloWorld
```
Now we will setup a new script in package.json to launch the test.
```
"test": "mocha --watch --require babel-core/register",
```
Now lets try it
```
npm test
```
You should see something like this
```
> blah@1.0.0 test /Users/jfernandes/dev/data/repo/scv/builder-react-scv/blah
> export NODE_PATH=./ && mocha --compilers js:babel-register --recursive



  hello
    ✓ should return a greeting to the parameter


  1 passing (88ms)
```

## Fixing eslint

We should update the script so that eslint also includes the tests.
Edit package.json and add
```
"lint-all": "eslint index.js test/*"
```
Now if you run
```
npm run lint-all
```
You will see many errors complaining about "describe" and "it" as being unknown functions.

We need to tell to eslint that any content below "test" folder is a "mocha" code.

Create a file test/.eslintrc with the following content
```
env:
  node: true
  mocha: true
```
Now run again

## Host React Frontend Static

- Build React file into `build` folder
```
yarn build
```
- Add the code below to server.js
```javascript
app.use('/', express.static('client/build'))
```

## Reference

https://javierfernandes.gitbooks.io/rest-api-babel-express/content/nodeapp.html

https://expressjs.com/en/starter/static-files.html