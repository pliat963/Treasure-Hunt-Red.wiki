## How to add a third (or more) treasure to the game?

1. Edit the next two lines according to the new treasure's network name and password, and paste them at the end of the file [SECRETS.h](https://github.com/pliat963/Treasure-Hunt-Red/blob/main/treasure_hunt/hunter/SECRETS.h)

```
#define SSID_3 "wifi_name"
#define PASSWORD_3 "password3"
```
 
2. At [Game.h](https://github.com/pliat963/Treasure-Hunt-Red/blob/main/treasure_hunt/hunter/Game.h) (line 16), replace the "treasures info" section by this:

```
 //treasures info: ------------------------------------------------------------------------------
 #define MAX_TREASURES_NUMBER 3 
 const char *ssids[MAX_TREASURES_NUMBER] = {SSID_1, SSID_2, SSID_3}; //defined at SECRETS.h
 const char *passwords[MAX_TREASURES_NUMBER] = {PASSWORD_1, PASSWORD_2, PASSWORD_3}; //defined at SECRETS.h
 //----------------------------------------------------------------------------------------------
```

3.  At [DEFAULT_PARAMETERS.h](https://github.com/pliat963/Treasure-Hunt-Red/blob/main/treasure_hunt/hunter/DEFAULT_PARAMETERS.h) (line 4) change "TREASURES_NUMBER_D" to 3

4.  Upload the updated hunter code to the hunter, and play using default settings (skip the start menu).