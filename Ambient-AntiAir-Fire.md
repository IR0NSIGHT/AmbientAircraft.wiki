# AMBIENT_AA
Immersive Anti-Aircraft fire that misses the plane on purpose, not endangering any aircraft, but creating a feeling of extreme danger <br>
__Developed and tested in multiplayer__.

The intention of this script is to create AA fire that feels very dangerous to the players, but is safe to fly through.<br>
The script was developed mainly around smaller helicopters but works well enough with most types of aircraft. It takes over control of AI-AA guns and has the AI fire large volleys in the general direction of any enemy aircraft within range. All aircraft are magically detected by the AI, the shots will be aimed at a dummy target offset to the aircraft. 

## Showcase video:
https://youtu.be/VccGZs8KudA

## How to use:
- Download the example mission. 
- Copypaste the IRN" folder and description.ext file into your own mission folder.
- place an AA gun with AI crew in Eden editor
- Editor: put ```[this] spawn IRN_fnc_aaAmbient``` into the AA guns init in Eden editor.
- Zeus: put ```[_this] spawn IRN_fnc_aaAmbient";``` into the AA guns command field in Zeus.
- AA Gun will run the script as long as its alive.

## Modes:
2 modes are available: 
- __ambient__ (0): All AA fire misses the aircraft, engange up to 3km<br>```[this, 0] spawn IRN_fnc_aaAmbient;```
- __hybrid__ (1): Ambient fire up to 3km, direct+deadly fire for <1000m<br>```[this, 1] spawn IRN_fnc_aaAmbient";```



## Tested:
- in Singleplayer
- in Multiplayer, 12+ Player mission
- with Huron Helicopter set to "slow speed"
- with Huron Helicopter landing right next to multiple AA guns (ZSU Tigris)
- with Littlebird set to "standard speed"

## Limitations:
- aircraft might be very, very unlucky and get hit, usually when flying right towards the AA gun.
- Only aircraft are targetted, any non-aircraft units are ignored (on purpose)
- AI will engage all enemy aircraft within a 2km radius. Engagement range might be lower for guns that can't operate that far (HMG on a tripod f.e.)

## TODO:
- allow a "turn off" button to return to defautl behaviour

## Bugs:
- none know to date
