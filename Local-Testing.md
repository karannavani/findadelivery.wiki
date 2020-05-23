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
`firebase emulators:start`