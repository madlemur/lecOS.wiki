Initial 0.1.0 functionality

**GLOBALS** (*lec_os.ks*) // Key functions of lecOS
+ *lexicon* `import`(*filename*)
+ *void* `export`(*lexicon*) // If the exported lexicon has an `init` key, it will attempt to run it _before_ adding it to the library list
+ *bool* `isImported`(*libname*) // The filename of the library w/o the .ks or path. `/lib/text.ks` becomes `text`
+ *void* `phud`(*string*, *delay*=`3`, *position*=`2`, *size*=`40`, *color*=`YELLOW`, *echo_console*=`FALSE`)
+ *void* `pout`(*string*)
+ *void* `plog`(*string*)
+ *bool* `slog`(*filename*)
+ *string* `padRep`(*width*, *char*, *string*)
+ SAFENAME Ships name with spaces replaced with underscores

**__** (*lec_os.ks*) // Some basic, all around useful functions
+ *void* `stage`()
+ *degrees* `mAngle`(*degrees*) // Normalize an angle to [0, 360]
+ *void* `killWarp`()
+ *bool* `warpUntil`(*seconds_UT*, *stop_delegate*=`{ RETURN FALSE. }`) // Warp to a specific TIME:SECONDS or until the delegate function returns `true`
+ *bool* `doWarp`(*seconds*) // Warp for a given number of seconds

**diskio** (*diskio.ks*) // Helpers for navigating the filesystem
+ *bool* `init`()
+ *filepath* `findfile`(*filename*) // Checks for the file
+ *filepath* `findspace`(*filename*, *bytes*=256) // Checks for free space
+ *filepath* `loadfile`(*filename*, *delete_original*=`FALSE`) // finds a file and copies it from archive (if needed)
+ *void* `runfile`(*filepath*) // Runs the given filepath (use findfile or loadfile to get the path)
+ *void* `delfile`(*filename*) // Deletes the file

**volmgt** (*volmgt.ks*) 
+ *bool* `init`() // This overwrites the functions in the diskio library with multi-volume versions

**diskio** (*volmgt.ks*) // Helpers for multi-core systems
+ *filepath* `findfile`(*filename*) // Searches all volumes for the file
+ *filepath* `findspace`(*filename*, *bytes*) // Searches all volumes for free space

**time** (*time.ks*)
+ *void* `setTime`(*timename*, *time*=`TIME:SECONDS`)
+ *seconds* `diffTime`(*timename*)
+ *seconds* `stageTime`()

**text** (*text.ks*)
+ *string* `formatTS`(*seconds_UT*, *seconds_from*=`TIME:SECONDS`)
+ *string* `formatMET`()

**mission** (*mission.ks*)
+ *bool* `loadMission`(*filepath*, *string*=`padRep(0,'_',SHIP:NAME)`)
+ *void* `runMission`(*string*=`padRep(0,'_',SHIP:NAME)`)
+ *bool* `next`()
+ *bool* `addEvent`(*string*, *delegate*)
+ *bool* `hasEvent`(*string*)
+ *bool* `pauseEvent`(*string*)
+ *bool* `startEvent`(*string*)
+ *bool* `delEvent`(*string*)
+ *bool* `hasRunmode`(*string*)
+ *string* `appendRunmode`(*string*, *delegate*)
+ *bool* `setRunmode`(*string*)
+ *string* `currRunmode`()
+ *bool* `endMission`()
+ *bool* `addData`(*string*, *mixed*, *bool*=`FALSE`)
+ *bool* `delData`(*string*)
+ *mixed* `getData`(*string*)
+ *bool* `hasData`(*string*, *bool*=`TRUE`)

**launcher** (*launcher.ks*)
+ *bool* `init`()
+ *bool* `setLaunchParameters`(
    *pitch_altitude*=`250`,
    *curve_altitude*=`BODY:ATM:HEIGHT * 0.9`,
    *curve_delegate*=`{ IF ALTITUDE < pitch_altitude RETURN 90. RETURN MIN(90,MAX(0, MAX(90 * (1 - SQRT(ALTITUDE/curve_altitude)),45-VERTICALSPEED))). }`
  )
+ *lexicon* `calcLaunchDetails`(*altitude*, *inclination*=`0`, *LAN*=`''`)
+ *degrees* `getBearing`()
+ *degrees* `getPitch`()
+ *percentage* `getThrottle`()

**events** (*events.ks*)
+ *bool* `init`()
+ *void* `checkForStaging`()
+ *void* `jettisonFairings`()
+ *void* `enableComms`()
+ *void* `transmitScience`()