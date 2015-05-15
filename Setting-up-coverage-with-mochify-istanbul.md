You can use mochify together with the mochif-istanbul plugin to generate coverage reports. The easiest way to do this is an npm run script.

### Setting up a run script

Add the dependencies and a "scripts" section to your package.json:

```
"scripts": {
  "cover": "mochify --plugin [ mochify-istanbul --report text ]"
},
"dependencies": {
  "mochify": "^2.8",
  "mochify-istanbul": "^2.1"
}
```

Now you can run your tests and get a coverage summary printed on the console:

```
$ npm run cover
```

### Excludes

In case you want to exclude assets that get required:

```
"scripts": {
  "cover": "mochify --plugin [ mochify-istanbul --report text --exclude '**/*.mustache' ]"
}
```

### Configs

Move the reporter into a config to allow override:

```
"config": {
  "cover_report": "text"
},
"scripts": {
  "cover": "mochify --plugin [ mochify-istanbul --report $npm_package_config_cover_report ]"
}
```

This allows you to override the reporter when invoking the script:

```
$ npm run cover --my-package:cover_report=cobertura
```

You can also put this into a separate run script, for example to have a command to export a cobertura report on a Jenkins build.

### All together

```
"config": {
  "cover_report": "text"
},
"scripts": {
  "cover": "mochify --plugin [ mochify-istanbul --report $npm_package_config_cover_report ]",
  "cover:cobertura": "npm run cover --$npm_package_name:cover_report=cobertura"
},
"dependencies": {
  "mochify": "^2.8",
  "mochify-istanbul": "^2.1"
}
```
