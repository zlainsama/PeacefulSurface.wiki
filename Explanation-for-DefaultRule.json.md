**You can have multiple rules running at same time by using multiple json files, just duplicate DefaultRule.json and rename it to a name you can understand.**
***
```json5
{
  "Disabled": false,  // if this is set to true, this rule is disabled.
  "Living": false,  // if this is set to true, this rule will only target entities that are considered Living. (Is not miscellaneous)
  "Monster": true,  // if this is set to true, this rule will only target entities that are considered Monster. (Is not friendly)
  "Animal": false,  // if this is set to true, this rule will only target entities that are considered Animal. (Is persistent and friendly)
  "UseMobFilter": true,  // if this is set to true, this rule will use 'mobFilter' and 'InvertedMobFilter'.
  "UseDimensionFilter": true,  // if this is set to true, this rule will use 'dimensionFilter' and 'InvertedDimensionFilter'.
  "UseBiomeFilter": false,  // if this is set to true, this rule will use 'biomeFilter' and 'InvertedBiomeFilter'.
  "UseLunarNameFilter": false,  // if this is set to true, this rule will use 'lunarNameFilter' and 'InvertedLunarNameFilter'.
  "Checking_LightLevel": true,  // if this is set to true, this rule will use 'LightLevel' and 'InvertedLightLevelChecking'.
  "Checking_Altitude": false,  // if this is set to true, this rule will use 'Altitude' and 'InvertedAltitudeChecking'.
  "Checking_BlockLight": false,  // if this is set to true, this rule will use 'BlockLight' and 'InvertedBlockLightChecking'.
  "Checking_SkyLight": false,  // if this is set to true, this rule will use 'SkyLight' and 'InvertedSkyLightChecking'.
  "Sunny": false,  // if this is set to true, this rule will prevent the spawning when current dimension is considered Sunny.
  "Raining": false,  // if this is set to true, this rule will prevent the spawning when current dimension is considered Raining.
  "Thundering": false,  // if this is set to true, this rule will prevent the spawning when current dimension is considered Thundering.
  "Day": false,  // if this is set to true, this rule will prevent the spawning when current dimension is considered in Day time.
  "Night": false,  // if this is set to true, this rule will prevent the spawning when current dimension is considered in Night time.
  "InvertedMobFilter": false,  // see 'mobFilter' for more info.
  "InvertedDimensionFilter": false,  // see 'dimensionFilter' for more info.
  "InvertedBiomeFilter": true,  // see 'biomeFilter' for more info.
  "InvertedLunarNameFilter": false,  // see 'lunarNameFilter' for more info.
  "InvertedLightLevelChecking": false,  // see 'LightLevel' for more info.
  "InvertedAltitudeChecking": false,  // see 'Altitude' for more info.
  "InvertedBlockLightChecking": false,  // see 'BlockLight' for more info.
  "InvertedSkyLightChecking": false,  // see 'SkyLight' for more info.
  "mobFilter": "(\\bminecraft:slime\\b)",  // this is a regex, entities that match this will be ignored by this rule. if 'InvertedMobFilter' is set to true, entities that do not match this will be ignored by this rule.
  "dimensionFilter": "(\\bminecraft:the_end\\b)|(\\bminecraft:the_nether\\b)",  // this is a regex, dimensions that match this will be ignored by this rule. if 'InvertedDimensionFilter' is set to true, entities that do not match this will be ignored by this rule.
  "biomeFilter": "(\\bminecraft:plains\\b)",  // this is a regex, biomes that match this will be ignored by this rule. if 'InvertedBiomeFilter' is set to true, entities that do not match this will be ignored by this rule.
  "lunarNameFilter": "(\\benhancedcelestials:blood_moon\\b)",  // this is a regex, lunar events that match this will be ignored by this rule. if 'InvertedLunarNameFilter' is set to true, entities that do not match this will be ignored by this rule.
  "LightLevel": 0,  // this is an integer, this rule will prevent the spawning if the spawning location has a light level above this value. if 'InvertedLightLevelChecking' is set to true, this rule will prevent the spawning if the spawning location has a light level of this value or below.
  "Altitude": 60,  // this is an integer, this rule will prevent the spawning if the spawning location has an altitude above this value. if 'InvertedAltitudeChecking' is set to true, this rule will prevent the spawning if the spawning location has an altitude of this value or below.
  "BlockLight": 0,  // this is an integer, this rule will prevent the spawning if the spawning location has a block light level above this value. if 'InvertedBlockLightChecking' is set to true, this rule will prevent the spawning if the spawning location has a block light level of this value or below.
  "SkyLight": 0,  // this is an integer, this rule will prevent the spawning if the spawning location has a sky light level above this value. if 'InvertedSkyLightChecking' is set to true, this rule will prevent the spawning if the spawning location has a sky light level of this value or below.
  "MoonPhase": 0,  // this is an integer, if set to above 0 and below 9, this rule will only work during corresponding moon phases.
  "Difficulty": 0,  // this is an integer, if set to above 0 and below 5, this rule will only work if current dimension is in corresponding difficulties.
  "DisabledUnderBloodmoon": false,  // if set to true, this rule will be disabled when current dimension is considered undergoing a BloodMoon.
  "DisabledWhenSunny": false,  // if set to true, this rule will be disabled when current dimension is considered Sunny.
  "DisabledWhenRaining": false,  // if set to true, this rule will be disabled when current dimension is considered Raining.
  "DisabledWhenThundering": false,  // if set to true, this rule will be disabled when current dimension is considered Thundering.
  "DisabledWhenDay": false,  // if set to true, this rule will be disabled when current dimension is considered in Day time.
  "DisabledWhenNight": false  // if set to true, this rule will be disabled when current dimension is considered in Night time.
}
```