**For notification related configuration, read this [wiki](https://github.com/azhuge233/SteamDB-FreeGames-dotnet/wiki/Config-Description)**.

## Auto claim

|      Name      |  Type  |    Default    | Description                           |
| :------------: | :----: | :-----------: | ------------------------------------- |
| EnableAutoClaim |  bool  |    `true`     | Enable/Disable auto claim giveaway function. |
| Cookie  | string | Empty as in `""` | GOG login credential cookies                   |

### How to get the cookies

- Login GOG account.
- Open browser's Developer Console in current tab, navigate to Network tab.
- Visit [https://www.gog.com/giveaway/claim](https://www.gog.com/giveaway/claim).
  - Normally you will find result like `{"message":"Already claimed"}`, if the `message` is `Unauthorized` it means you're not logged in.
- Select `claim` entry under Network tab, copy all the content found in the cookie header.
- Paste it in config file.

Again, auto claim is not fully developed (and tested), the cookie may expired frequenly.