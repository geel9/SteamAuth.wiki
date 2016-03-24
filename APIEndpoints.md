# APIEndpoints
The first file in the C# library. Contains one class with constant and static strings for SteamAPI base URLs, Steam Community base URLs, and other URLs needed for the program operate properly.

That said, you should **never** change the values of these strings, as they provide the main links the program goes to for getting tokens and getting query time.

## Classes
* APIEndpoints

### Variables
* STEAMAPI_BASE
     * The base URL for the Steam API
* COMMUNITY_BASE
     * The base URL for the Steam Community
* MOBILEAUTH_BASE
     * Provides a base URL for MOBILEAUTH_GETWGTOKEN
* MOBILEAUTH_GETWGTOKEN
     * Used as URL for refreshing the Steam session
* TWO_FACTOR_BASE
     * A base for TWO_FACTOR_TIME_QUERY
* TWO_FACTOR_TIME_QUERY
     * Used to align time with server