Wiht the out of the box version of 36C3-penta-tournament you will need to start your tournament every time the flask instance restarts, which can be quite time consuming over the time. For the purpose of such *static* variables it's better to use a `preenv.json` file in the main directory of 36C3-penta-tournament.

This file is directly setting attributes on the app instance so certain rules should be applied:
- Don't overwrite other attributes, such as db, auth or config
- only limit yourself to what's really needed


Template preenv.json (36C3-penta-tournament/preenv.json):
```json
{
  "master_name": "" (string),
  "tournament_name": "" (string),
  "running": boolean (true),
  "use_auth": boolean (true),
  "password": "" (string),
  "username": "" (string,
  "force": true 
}
```

Everythin in `()` should be removed and fields like boolean needs to be replaced with your desired behavior, the same applies to field like master_name etc.
In the end it should loo similiar to this:
```json
{
  "master_name": "Tosaka",
  "tournament_name": "War for the holy grail",
  "running": true,
  "use_auth": true,
  "password": "PentaGame2019",
  "username": "penta",
  "force": true
}
```