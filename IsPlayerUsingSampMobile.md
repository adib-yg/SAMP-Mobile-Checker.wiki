# Description
Is the player use sa-mp mobile?

## Syntax

```pawn
bool: IsPlayerUsingSampMobile(playerid)
```

| Params | Definition |
| ----------- | ----------- |
| playerid | The id of the player |

## Returns
`true` if player using sa-mp mobile, otherwise `false`

## Usage
```pawn
public OnPlayerSpawn(playerid) 
{
    if(IsPlayerUsingSampMobile(playerid)) 
    {
        SendClientMessage(playerid, -1, "You are using SA-MP Mobile client!");
    }
}
```