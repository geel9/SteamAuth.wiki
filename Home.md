# Welcome to the SteamAuth wiki!
SteamAuth is a C# library that provides vital Steam Mobile Authenticator functionality. 

This wiki talks about the library, if you're looking for a program built on this library that acts as the Steam Mobile Authenticator, you can go [here to the SteamDesktopAuthenticator](https://github.com/Jessecar96/SteamDesktopAuthenticator)

## This library currently can:
* Generate login codes for a given Shared Secret
* Login to a user account
* Link and activate a new mobile authenticator to a user account after logging in
* Remove itself from an account
* Fetch, accept, and deny mobile confirmations

## It requires
* Newtonsoft.Json

## Main usage
To generate login codes if you already have a Shared Secret, simply instantiate a `SteamGuardAccount` and set its `SharedSecret`. Then call `SteamGuardAccount.GenerateSteamGuardCode()`.

To add a mobile authenticator to a user, instantiate a `UserLogin` instance which will allow you to login to the account. After logging in, instantiate an `AuthenticatorLinker` and use `AuthenticatorLinker.AddAuthenticator()` and `AuthenticatorLinker.FinalizeAddAuthenticator()` to link a new authenticator. **After calling AddAuthenticator(), and before calling FinalizeAddAuthenticator(), please save a JSON string of the `AuthenticatorLinker.LinkedAccount`. This will contain everything you need to generate subsequent codes. Failing to do this will lock you out of your account.**

To fetch mobile confirmations, call `SteamGuardAccount.FetchConfirmations()`. You can then call `SteamGuardAccount.AcceptConfirmation` and `SteamGuardAccount.DenyConfirmation`.

### More info
More information about the various source files is on right hand side (WIP), hopefully Geel will help with some of it so this can be better documented for the better. Also this is home page should probably be changed because right now it's just a copy paste of the read me.

I'm not good at design.