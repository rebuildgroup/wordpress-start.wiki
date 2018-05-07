# Staging Server Access
Developers requiring access this environment will need the following:
* Public Key added to server/account
* SSH Client
* Login Username

## SSH Key
Use a creation method of choice to generate a 2048 bit key pairing and submit the public key to sys admin.

## SSH Client
Create a new connection with your client of choice to the public IP of the dev server (unix20) and ensure that your connection uses your private key in the authentication process.

IP: `204.13.232.121`
login: `{username}` _This will be provided on a case-by-case basic._

## Notes
All sites are inside the `~/sites/` folder for each account; the folder name should be the full development URL.  If there are multiple sites for a specific account they will be enumerated, or noted, accordingly.  These sites should all pull a development branch, however in some instances it may be necessary to switch branches for presentation purposes.

## Git
Pulls use the SSH method - if you are prompted for a username/password please communicate to sys admin.



