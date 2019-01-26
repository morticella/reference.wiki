# Start a new typescript project step by step

```
$ npm install rxjs webpack webpack-dev-server typescript ts-loader
```
if you don't have already installed webpack CLI
```
$ npm install webpack-cli --save-dev
```

Let’s add a script with name start to the scripts section in package.json

```
"scripts": {
    "start": "webpack-dev-server --mode development"
  },
```