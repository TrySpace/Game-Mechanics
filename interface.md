# Immersive
Interface should be immersive wherever it can.
Not all games have health or ammo, but most games have some sort of status or meter like stamina or mana etc.
When using 2d screen elements, default to immersive-auto; show only when used or needed (or appears when certain button is pressed, like scan shows the compass briefly)

# First person
Ammo shows on on weapon (make sure weapon is visible for most of the time/actions when relevant)
Health might be shown by red outline of screen, or on other hand (other hand briefly shows when health changes)
Other things might be shown through a button press that brings up a device in front instead of a 2D menu opening.

# Third person
Health or status shows on back.

# Controls & Status
When things are carried like weapons or devices that have a function, prefer visible status on device itself.

# Compass
Prefer topscreen thin line of compass with POI points that responds to player direction.

# Overviews
Keep as much immersion as possible, i.e. don't interrupt or cut the camera to something else, always try to swipe the camera to another view when possible. Or transition from current place to another in stages (e.g. moving planets would be zoom out to high top down view until planet view, then zoom out planet to small, then pan camera to new planet and zoom in vice versa towards character or location)
## Map
Swipe camera up to top down view from character and vice versa when closing.
## Character
Swipe camera to side profile and show 2d interface stats around it. Blur background, or fade to black and fade in new background; smoothly.

# Interaction
Control surfaces, desks or singular objects etc.
Prefer to have all interaction from 1st person; knobs levers etc, and avoid finickyness and have broad interaction hotspots for controls when controls are not too close to eachother (also: avoid putting too many small controls next to eachother.)
If third person make sure the camera can see what you point at, an if necessary bring in camera closer when you are in front of an interactible surface that requires multiple interactions (not a singular button or object etc)

# Tutorial messages
Option to show tutorial or help messages.
Only show each message once, and remember what has been shown to player; can be reset with button in settings.

# Log console
Default accessible with ~, slides down a 50% transparent console with latest logs. Can change log-level, and type commands. /help will list all available commands.
Some commands are always included in the same gametypes/engines, others are specific for the game. They are groupoed as such; default, engine, game-specific etc.