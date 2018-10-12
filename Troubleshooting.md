```
DN51ro1m:StanfordDaily_Mobile ciellaouyang$ react-native run-ios
Found Xcode workspace StanfordDaily.xcworkspace
xcrun: error: unable to find utility "instruments", not a developer tool or in PATH

Command failed: xcrun instruments -s
xcrun: error: unable to find utility "instruments", not a developer tool or in PATH


Error: Command failed: xcrun instruments -s
xcrun: error: unable to find utility "instruments", not a developer tool or in PATH

    at checkExecSyncError (child_process.js:602:13)
    at Object.execFileSync (child_process.js:622:13)
    at Object.runIOS [as func] (/Users/ciellaouyang/repos/StanfordDaily_Mobile/node_modules/react-native/local-cli/runIOS/runIOS.js:76:17)
    at Promise.resolve.then (/Users/ciellaouyang/repos/StanfordDaily_Mobile/node_modules/react-native/local-cli/cliEntry.js:117:22)
    at <anonymous>
```

https://stackoverflow.com/questions/39778607/error-running-react-native-app-from-terminal-ios