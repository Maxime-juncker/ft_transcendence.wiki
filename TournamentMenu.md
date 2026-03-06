# Tournament Menu

## Create a tournament and connect to it
```javascript
ws = new WebSocket(`wss://${window.location.host}/api/tournament/create?token=<token>`);

```


## Join a tournament
```javascript
ws = new WebSocket(`wss://${location.host}/api/tournament/join?lobbyId=${encodeURIComponent(<tournamentId>)}`);

```