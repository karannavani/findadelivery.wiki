## Requirements
* Java SDK 8 or above - Recommend installing [SDKMAN](https://sdkman.io/install) and running:

`sdk install java`

* Node - version that matches what's specified in the package.json. Recommend installing nvm to allow flexible switching.

## Setting up the emulator
Go to the functions folder, make sure you have the Firebase CLI installed and then initialise the Firebase emulator with

`firebase init emulators`

You will be prompted with the following questions as part of the setup:
* Which Firebase emulators do you want to set up? Press Space to select emulators, then Enter to confirm your choices? <br>
Select **Functions, Firestore and Pubsub** <br>
Just press enter (select the default) for the rest UNTIL you are prompted with 

* 'Would you like to download the emulators now?'<br>
Select **Yes**

## Starting the emulator
Before starting the emulator, you will need to generate a file with the API keys that any Firebase Functions might be using. You can do this by running the following command in /functions:

`firebase functions:config:get > .runtimeconfig.json`

You should see a JSON file with secrets be created in your directory. **THIS FILE SHOULD NEVER BE COMMITTED.** It should already be part of the .gitignore found in /backend, but stay vigilant.

Once you have the JSON with the secrets ready, you can start the emulator with:

`firebase emulators:start`

## Testing via the frontend locally
In development mode, the frontend is configured to speak to the emulator database, instead of the live production database.

This is configured in app.module.ts in the `providers` array as: 
```
    {
      provide: SETTINGS,
      useValue: environment.production
        ? undefined
        : {
            host: 'localhost:8080',
            ssl: false,
          },
    }
```

You shouldn't have the need to change this configuration unless you want to explicitly use local with the production database.

To ensure that the client and the emulator work correctly together, make sure to *sign out* if you are already logged in and then sign back in so that the local database can create your user record.