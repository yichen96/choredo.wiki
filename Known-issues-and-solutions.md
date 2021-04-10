Sadly, Apple didn't make it easy to collaborate and distribute applications of open source.

For those of you trying to run this project locally here's a list of known issues and possible solution.

***

### 1

> There are no accounts registered with Xcode. Add your developer account to Xcode

**Solution**: Sign up to an Apple Developer account (free, you don't need the developer membership), then add your account to Xcode and generate certificate. Change the team to your own account.

### 2

> No profiles for 'infinite draft.Choredo' were found: Xcode couldn't find any iOS App Development provisioning profiles matching 'infinite draft.Choredo'

**Solution**: Rename bundle identifier.

### 3

> One of the paths in DEVELOPMENT_ASSET_PATHS does not exist: /Users/<username>/Documents/choredo/Choredo/Preview Content

**Solution**: Create a folder named "preview content", move .xcassets inside.
