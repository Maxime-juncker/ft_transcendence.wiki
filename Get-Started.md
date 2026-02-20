### First of all you will need a copy of ft_transcendence running

Clone the project
```bash
git clone https://github.com/Maxime-juncker/ft_transcendence && cd ft_transcendence
```

Before running the project you will need a .env file in the root directory (a .env-sample is provided just rename it to .env)
| variable   | description                                          |
|------------|------------------------------------------------------|
| HOST       | hostname or ip used for oauth2 (leave to localhost)  |

\
Once you're done just make, the initial build will take some time.
```bash
make
```
***
## Make Basic Request
Once ft_transcendence is running, it's time to make some requests!
The API will always return a response in the JSON format.

### How to get public user infos
Just to test if ft_transcendence is running correctly, try this request:
```
curl -k https://localhost:8081/api/user/get_profile_name\?profile_name\=bot
```
This command should return the public infos of the bot user.
