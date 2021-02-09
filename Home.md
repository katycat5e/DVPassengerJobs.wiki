## Named Trains Config File Format

Config files for generating special/express trains should be named "pj_specials.xml" and placed inside the folder of (one of) the skins that makes up the train.

Example path:
`steamapps/common/Derail Valley/Mods/SkinManagerMod/Skins/CarPassenger_Red/My_Lovely_Skin/pj_specials.xml`

Here is the contents of an example xml file:

```xml
<SpecialTrainConfig>
	<Train Name="Broadway Limited" CarType="Red" Skin="PRR,PRR_Modernism" IDAbbrev="PRR" ExpressOnly="true"/>
</SpecialTrainConfig>
```

* Name - the name of the train used on job booklets and platform signs
* CarType - Red, Green, or Blue (case insensitive) - the TrainCarType to be used (must match all specified skins)
* Skin - comma-separated list of skin names to be used in the train consists. Case-sensitive
* IDAbbrev - Reporting mark used as the job ID prefix for these trains (eg PRR-42)
* ExpressOnly - (optional, default=false) whether the skins for this train can be used on normal trains