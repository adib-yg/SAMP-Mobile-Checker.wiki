# Description
This callback is called when the player connects the server with the sa-mp mobile client.

## Usage

```pawn
public OnPlayerConnectViaSampMobile(playerid) 
{
    SendClientMessage(playerid, -1, "You are using SA-MP Mobile client!");
}
```