### first off all you will need a copy of ft_transcendence running

clone the project
```bash
git clone https://github.com/Maxime-juncker/ft_transcendence && cd ft_transcendence
```

before running the project you will need a .env file in the root directory (a .env-sample is provided just rename it to .env)
| variable   | description                                          |
|------------|------------------------------------------------------|
| HOST       | hostname or ip used for oauth2 (leave to localhost)  |
| JWT_SECRET | the secret phrase used for jwt encryption            |

\
once you're done just make, the initial build will take some time.
```bash
make
```
***
## Make Basic Request
once ft_transcendence is running it's time to make some request!
the api will always return response in the json format.

### how to get public user infos
just to test if ft_transcendence is running correctly, try this request:
```
curl -k https://localhost:8081/api/user/get_profile_name\?profile_name\=bot
```
this command should return the public infos of the bot user.
