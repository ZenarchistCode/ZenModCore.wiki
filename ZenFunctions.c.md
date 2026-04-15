There are 2 function classes in this core mod. One is in `3_game` scope, the other is in `4_world` scope and inherits from the `3_game` functions.

The `3_game` function class is `ZenGameFunctions.c`, and the `4_world` class is `ZenFunctions.c`.

This means you can use `ZenGameFunctions.*` in any class contained in the `3_game` scope or the `4_world` and `5_mission` scopes, but you can only use `ZenFunctions.*` in the `4_world` and `5_mission` scopes, and in `4_world` and above you can use `ZenFunctions.*` to reference any function contained in `ZenGameFunctions`.

Here is a brief overview of some of the included functions - check the mod's source code for more detailed documentation or parameter lists:

# ZenGameFunctions.c

Available in `3_game` scope and above:

```
void ZMPrint(Object obj)		// Prints the given string/object with a timestamp to printlogs

//! GENERAL HELPER FUNCTIONS
bool IsFreshWipe() 				// Returns true if this is the FIRST startup of a new server wipe.
bool EndsWith(str, str) 		// Returns true if the given string ends with the given suffix
bool IsKeyNumber(int keyCode)	// Returns true if the given key is a number (or backspace/caret mover)
bool IsNumberChar(str)			// Returns true if the given single letter/character is a number 
bool IsAllNumbers(str)			// Returns true if the given string is only numbers
int CountInString(str, str)		// Returns how many times the second string appears in the first
string GetMapLinkPosition(pos)	// Returns a Izurvie map link to the given vector coordinates
vector GetWorldCenterPosition()	// Returns the true vector coordinates of the map's center position
int GetSurfaceParticleType(pos)	// Returns the particle ID for the given vector position

// SEASONAL MOD FUNCTIONS
bool IsDeepWinter()				// Returns true if WinterChernarusV2 or WinterLivonia mods are present
bool IsLateOrEarlyWinter()		// Returns true if Early Winter Chernarus/Livonia mods are present
bool IsWinter()					// Returns true if EITHER deep winter or early winter mods are present
	
// DATE-BASED FUNCTIONS
bool IsChristmas()				// Returns true if server irl date is >= 24th December & <= 25th
bool IsEaster()					// Returns true if server irl date is >= 5th April & <= 6th
bool IsHalloween()				// Returns true if server irl date is >= 30th October & <= 31st
bool IsAustraliaDay()			// Returns true if server irl date is >= 25th January & <= 27th
	
// OBJECT FUNCTIONS

void AlignToTerrain(Object obj) // Aligns the given object to the underlying terrain slope
	
// Spawns the given object with the given parameters and returns it
Object SpawnObject(string type, vector position, vector orientation = "0 0 0", float scale = 1.0, int flags = ECE_SETUP, bool allowDuplicate = true)
	
// Spawns the given object with the relative offsets to the parent object
Object SpawnObjectRelative(
	Object parent,
	string type,
	vector localOffsetPos,
	vector localOffsetOri = "0 0 0",
	float scale = 1.0,
	int createFlags = ECE_SETUP,
	int createRotationFlags = RF_IGNORE)
```