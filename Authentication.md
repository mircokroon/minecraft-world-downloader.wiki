# Authentication
If you are using the standard launcher, authentication should happen automatically. If your Minecraft installation cannot be found, you can indicate where it is located in the settings menu, or with `-m /path/to/.minecraft/`. By default, this is set to `%appdata%\.minecraft`.

If you are using a custom launcher, or authentication does not work for any reason, you need to enter your authentication details manually. 

## Manual authentication
When running the application directly, navigate to the `Authentication` tab in the settings GUI. Here you can enter your Minecraft username and your [access token](#access-token). 

If you're running the application from a commandline, you can use the `-u [USERNAME]` and `-t [ACCESS TOKEN]` arguments instead. 

## Access token
The access token is needed to authenticate with Mojang. It changes frequently and cannot be used to gain permanent access to your account. To ensure that it you are using the latest token, it is recommend to start Minecraft before locating the token.

The access token is over 300 characters long and will typically be the longest line in any file it is stored in.

#### Standard launcher
For the standard launcher, the access token can be found in `.minecraft\launcher_accounts.json`. An example of this file and where to find your access token can be seen below. When there are multiple accounts, look for the matching username not far below the token.
```json
{
  "accounts" : {
    active_account : {
      "accessToken" : your_access_token_here,
      "minecraftProfile" : {
        "id" : "...",
        "name" : matching_username
      },
      "...": "..."
    }
  },
  "activeAccountLocalId" : active_account ,
  "mojangClientToken" : "..."
}

```

#### MultiMC
When using MultiMC, the token will be stored in a file called `accounts.json` in the installation directory of MultiMC. The structure of this file is very similar to the default launcher's `launcher_accounts.json`.
