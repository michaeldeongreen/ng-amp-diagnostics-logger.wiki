# Overview of How ng-amp-diagnostics-logger was Created!

## Prerequisites

* angular-cli
* bash
* npm
* npmjs.com Account
* Visual Studio Code


### Create the Angular application and navigate to project directory
```bash
ng new ng-amp-diagnostics-logger && cd ng-amp-diagnostics-logger
```

#### Create the library
```bash
ng g library ngAmpDiagnosticsLogger --prefix=lib
``` 

### In angular.json change Angular application default output, so there will be no collisions with the library
```json
"outputPath": "dist/src",
```

### In ng-package.json for the library change the default output, so there will be no collisions with the main application
```json
"dest": "../../dist/lib",
```

### In the tsconfig.json file for the Angular application, update the library path.  This allows for testing the library using the main project
```json
    "paths": {
      "ng-amp-diagnostics-logger": [
        "dist/lib"
      ],
      "ng-amp-diagnostics-logger/*": [
        "dist/lib/*"
      ]
    }
```
### To Test!

First, make changes to your library.  Once this is done, compile and build the library:
```json
ng build ngAmpDiagnosticsLogger
```

Once this is done, you can test the changes in the main application because the path to the *typings* for the library is already referenced in the tsconfig.json file *path* section.

### To Publish

Update the library's package.json file version
```json
"version": "0.0.1",
```

Build the library

```json
ng build ngAmpDiagnosticsLogger
```
Navigate to the library output folder @ */(project-directory}/dist/lib/ng-amp-diagnostics-logger* and publish to npmjs.com.  If this is the first time publishing, you will need to run the npm [adduser](https://docs.npmjs.com/cli/adduser)

```bash
npm publish
```