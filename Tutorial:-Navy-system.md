**The navy system allows modders to add factions with their own pawns, ships and colors to SOS2.**

**Required knowledge:** SOS2 ship building (if you want to modify or create custom ships), [basic RW mod creation](https://rimworldwiki.com/wiki/RimWorld_1.3:_XML_Mod_Creation)

**Required tools (Optional):** [SOS2CK](https://github.com/SonicTHI/SaveOurShip2CreationKit)

1. (Optional) Use the CK to either make new ships from scratch or use existing ships.
2. Either create a new fleet def (3) or make a patch for an existing one (4).
3. Navy template, replace { } and add shipdefs ([navy examples](https://github.com/SonicTHI/SaveOurShip2Experimental/blob/main/1.4/Defs/Misc/SpaceNavyDefs.xml)):

```XML
<SpaceNavyDef ParentName="SpaceNavy">
	<defName>{your navy defname}</defName>
	<label>{your navy ingame name}</label>
	<factionDefs>
		<li>{faction that will use this navy}</li>
	</factionDefs>
	<bountyHunts>{true/false - will this navy ambush the player if they have a bounty}</bountyHunts>
        <crewDef>{PawnKindDef that overrides blue crew - optional}</crewDef>
        <marineDef>{PawnKindDef that overrides yellow crew - optional}</marineDef>
        <marineHeavyDef>{PawnKindDef that overrides red crew - optional}</marineHeavyDef>
	<colorPrimary>{main hull color - optional, example RGBA(0.196, 0.196, 0.196, 1.000)}</colorPrimary>
	<colorSecondary>{corner color - optional, example RGBA(0.196, 0.196, 0.196, 1.000)}</colorSecondary>
	<enemyShipDefs>
		<li>shipdef1</li>
		<li>shipdef2</li>
		<li>shipdef...</li>
	</enemyShipDefs>
</SpaceNavyDef>
```
4. Navy patch template, replace { } and add shipdefs ([patch examples](https://github.com/SonicTHI/SaveOurShip2Experimental/blob/main/1.4/Patches/patch_dlc.xml)):
```XML
<?xml version="1.0" encoding="utf-8" ?>
<Patch>
	<Operation Class="PatchOperationAdd">
		<xpath>Defs/SpaceNavyDef[defName="{spacenavydef_that_you_want_to_add_to}"]/enemyShipDefs</xpath>
		<value>
			<li>shipdef1</li>
			<li>shipdef2</li>
			<li>shipdef...</li>
		</value>
	</Operation>
</Patch>
```
5. Add the files and any custom ship(s) to your mod.
6. Enjoy.







