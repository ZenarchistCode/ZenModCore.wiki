This class is the base framework for all my config files.

It is a streamlined way to:

* Quickly add new JSON config settings to any mod.
* Register the config to automatically pre-load on game startup.
* Register the config as server-side only, client-side only, or both.
* Register the config to auto-sync via RPC when players connect.

It can also be used to create database-style configs which save to `mpmissions/map/storage_1`

I use this database feature for mods like my firewood piles mod which scans the map for firewood piles and saves their locations to this folder, which makes it easier to manage server wipes/map changes/etc instead of having these types of files stored in `profiles`.

Check through the source code to my other mods for robust examples of how to use this framework, but below is a basic overview.

# Initialization Functions & Variables

The main variables & functions you need to understand when interacting with this base config class are these:

```
// A global reference to your config's instance.
ref YourConfigClassName g_YourConfigName;

// This global getter structure makes my mod auto-load & register the config file if it is not loaded already.
static YourConfigClassName GetYourConfig()
{
	if (!g_YourConfigName) GetZenConfigRegister().RegisterConfig(YourConfigClassName);
	return g_YourConfigName;
}

// ZenConfigRegister handles all the management (loading, caching, client syncing etc) of config instances.
modded class ZenConfigRegister
{
	override void RegisterPreload()
	{
		super.RegisterPreload(); 
		RegisterType(ZenTestConfig); // This will force the game to create instance & auto-load this config type
	}
}

// Inherit your config from ZenConfigBase
class YourConfigClassName extends ZenConfigBase 
{
	override void OnRegistered()
	{
		g_YourConfigName = this; // Assign this instance to your global variable.
	}

	// Override any specific config functions you require here.
} 
```

# Main Config Functions

Override these functions to specify config parameters:

```
	// This will return either profiles/YourModName/
	// If it is running client-side, the GetClientProfilesFolder() will
	// automatically get the IP address + port number to use as a sub-folder
	// so that settings are server-specific instead of applying to all servers
	// running the mod.
	string GetRootFolder()       		
	{ 
		#ifdef SERVER
		return ZenConstants.GetProfilesFolder("YourModName"); 
		#else 
		return ZenConstants.GetClientProfilesFolder("YourModName");
		#endif
	}
	
	// Returns a sub folder (ie. filepath = GetRootFolder() + GetFolderName())
	string 			GetFolderName()       		{ return ""; } // "" = no subfolder
	
	// Don't override this unless you want to change the filename to be something other than ClassName.json
	string 			GetFileName()         		{ return ClassName() + ".json"; }
	
	// Changing this value will force a brand new file to be created. Whatever settings which can be 
	// loaded will be loaded from the old file, any incompatible setting values will be ignored, and 
	// the old file will be backed up to "YourConfigClassName.json.oldVersionNumber"
	string    		GetCurrentVersion()   		{ return "1.29.1"; }
	
	// This is used for only syncing a config file if its value differs from the server's.
	// For an example, see my ZenHints mod.
	string 			GetSyncVersion() 			{ return GetCurrentVersion(); }
	
	// Override this to tell the game whether or not to load this config from file or just create it in memory
	bool 			ShouldLoadConfig()			{ return true; }
	
	// Override this to tell the game this file should be loaded on the server 
	bool			ShouldLoadOnServer() 		{ return false; }
	
	// Override this to tell the game this file should be loaded on the client
	bool			ShouldLoadOnClient() 		{ return false; }
	
	// Override this to tell the game this file should be synced to the client when players login
	bool			ShouldSyncToClient()		{ return false; }
	
	// Override this to tell the game this file should be auto-saved when the server shuts down
	bool 			ShouldSaveOnShutdown() 		{ return false; }
	
	// Override this to tell the game this file should trigger debug prints
	bool 			ShouldDebugPrint()			{ return true; }
	
	// Returns true if the client has received the config from the server
	bool			HasReceivedSync()			{ return GetZenConfigRegister().HasReceivedSync(this); }
	
	// Due to the nature of config registration, all registered configs will load on both client & server
	// If a config is intended to be client or server-side only, override the relevant bool to force it to auto-delete
	// itself from memory if it's not required.
	bool			IsClientOnlyConfig()		{ return false; }
	bool 			IsServerOnlyConfig()		{ return false; }

	// Override this function to set your config's default values when it is initially generated
	void 			SetDefaults() {}
	
	// Override this function to handle specific migration updates from an old version to a new version
	void 			Migrate(string fromVersion, string toVersion) {}
```

Here is a basic code example for how to use this class:

```ref ZenTestConfig g_ZenTestConfig;

static ZenTestConfig GetZenTestConfig()
{
	if (!g_ZenTestConfig) GetZenConfigRegister().RegisterConfig(ZenTestConfig);
	return g_ZenTestConfig;
}

modded class ZenConfigRegister
{
	override void RegisterPreload()
	{
		super.RegisterPreload(); 
		RegisterType(ZenTestConfig); // This will force the game to create instance & auto-load this config type
	}
}

class ZenTestClass
{
	float SomeData = Math.RandomFloat01();
}

class ZenTestConfig_SyncPayload
{
	ref map<string, ref ZenTestClass> TestMap;

	void ZenTestConfig_SyncPayload()
	{
		TestMap = new map<string, ref ZenTestClass>;
	}
}

class ZenTestConfig : ZenConfigBase
{
	// -------------------------
	// CONFIG SETTINGS
	// -------------------------
	override void OnRegistered()
	{
		g_ZenTestConfig = this;
	}
	
	override string 	GetRootFolder()       		{ return ZenConstants.GetClientProfilesFolder(); }
	//override string 	GetFolderName()       		{ return ""; }
	//override string 	GetFileName()         		{ return "config.json"; }
	override string    	GetCurrentVersion()   		{ return "1.29.1"; }
	override bool		ShouldLoadOnServer() 		{ return true; }
	//override bool		ShouldLoadOnClient() 		{ return true; }
	override bool		ShouldSyncToClient()		{ return true; }
	override bool 		ShouldSaveOnShutdown() 		{ return true; }
	
	override bool ReadJson(string path, out string err)
	{
		return JsonFileLoader<ZenTestConfig>.LoadFile(path, this, err);
	}

	override bool WriteJson(string path, out string err)
	{
		return JsonFileLoader<ZenTestConfig>.SaveFile(path, this, err);
	}
	
	override protected bool BuildSyncPayload(out string payload, out string err)
	{
		return JsonFileLoader<ZenTestConfig>.MakeData(this, payload, err, false);
	}

	override protected bool ApplySyncPayload(string payload, out string err)
	{
		return JsonFileLoader<ZenTestConfig>.LoadData(payload, this, err);
	}
	
	// -------------------------
	// CONFIG VARIABLES
	// -------------------------
	bool EnablePumps;
	int  PumpCapacity;
	string NewVar;
	ref array<string> AllowedPumpTypes;
	ref map<string, ref ZenTestClass> TestMap;
	
	// -------------------------
	// CONFIG FUNCTIONS
	// -------------------------
	void ZenTestConfig();
	void ~ZenTestConfig();

	// -------------------------
	// OVERRIDE FUNCTIONS
	// -------------------------
	override void SetDefaults()
	{
		EnablePumps  = true;
		PumpCapacity = 100;

		if (!AllowedPumpTypes)
		{
			AllowedPumpTypes = new array<string>;
		}

		// don't Clear() unless you want to wipe user edits on every boot
		if (AllowedPumpTypes.Count() == 0)
		{
			AllowedPumpTypes.Insert("Land_WaterPump_DZ");
		}
		
		if (!TestMap)
		{
			TestMap = new map<string, ref ZenTestClass>;
		}
		
		if (TestMap.Count() == 0)
		{
			TestMap.Set("test", new ZenTestClass());
			TestMap.Set("test2", new ZenTestClass());
		}
		
		NewVar = "TEST!";
	}

	/*
	
	// -------------------------
	// FULL CONFIG CLASS SYNC (SIMPLE & EASY)
	// This approach copies the entire config class vars and replicates. You must explicitly define <ClassType> in JsonFileLoader.
	// This method works great with simple data types, but if you have complex maps/arrays/data structures
	// with custom classes in them (eg. map<MyClassKey, MyClassElement>) you might need to do the below method.
	// -------------------------
	override protected bool BuildSyncPayload(out string payload, out string err)
	{
		return JsonFileLoader<ZenTestConfig>.MakeData(this, payload, err, false);
	}

	override protected bool ApplySyncPayload(string payload, out string err)
	{
		return JsonFileLoader<ZenTestConfig>.LoadData(payload, this, err);
	}
	
	// -------------------------
	// SELECTIVE VARIABLES SYNC (COMPLEX)
	// If you only need to sync some data but not all data, split your config into 2 files if necessary 
	// and turn sync off on one of them. But otherwise if you want to keep all server config in one file
	// and still sync the data - or you're using complex data structures - this method may be your only option.
	// -------------------------
	override bool BuildSyncPayload(out string payload, out string err)
	{
		ZenTestConfig_SyncPayload snap = new ZenTestConfig_SyncPayload;

		// Copy into payload (so you never accidentally mutate your config during serialization)
		if (TestMap)
		{
			foreach (string k, ZenTestClass v : TestMap)
			{
				snap.TestMap.Set(k, v);
			}
		}

		// Serialize payload only (NOT the whole config)
		return JsonFileLoader<ZenTestConfig_SyncPayload>.MakeData(snap, payload, err, false);
	}

	override bool ApplySyncPayload(string payload, out string err)
	{
		// Ensure any containers exist before load (prevents null refs if loader behaves oddly)
		if (!TestMap)
		{
			TestMap = new map<string, ref ZenTestClass>;
		}

		ZenTestConfig_SyncPayload snap = new ZenTestConfig_SyncPayload;
		if (!JsonFileLoader<ZenTestConfig_SyncPayload>.LoadData(payload, snap, err))
		{
			return false;
		}

		// Robust: keep the same TestMap instance (in case other code holds a reference to it)
		TestMap.Clear();
		if (snap.TestMap)
		{
			foreach (string k, ZenTestClass v : snap.TestMap)
			{
				TestMap.Set(k, v);
			}
		}

		return true;
	}
	
	*/
	
	override void DoDebugPrint(string trigger = "")
	{
		ZMPrint("Debug print triggered by: " + trigger);
		ZMPrint("EnablePumps=" + EnablePumps + " NewVar=" + NewVar + " AllowedPumpTypesCount=" + AllowedPumpTypes.Count());
		
		foreach (string testStr : AllowedPumpTypes)
		{
			ZMPrint("testStr=" + testStr);
		}
		
		foreach (string key, ZenTestClass element : TestMap)
		{
			ZMPrint("key=" + key + " element=" + element.SomeData);
		}
	}
}
```