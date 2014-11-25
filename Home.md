About Configuration:

filteringRules - There are flags to control how things are checked by the mod, it's value is a combination of the following values. (default: MOB + CHECKING_LIGHTLEVEL = 2 + 4 = 6)

>DISABLED            = 0   // This means it will do nothing.

>LIVING              = 1   // With this, it will ignore non-living entities.

>MOB                 = 2   // With this, it will ignore non-hostile entities.

>CHECKING_LIGHTLEVEL = 4   // With this, it will check the following LIGHTLEVEL setting. If the light level is larger than the value of LIGHTLEVEL, the entity will not be able to spawn.

>RAINING             = 8   // With this, it will check if the world is raining (per-dimension). If not raining, the entity will not be able to spawn.

>THUNDERING          = 16  // With this, it will check if the world is thundering (per-dimension). If not thundering, the entity will not be able to spawn.

>DAY                 = 32  // With this, it will check if it is day time (per-dimension). If not day time, the entity will not be able to spawn. (this is the opposite of NIGHT)

>NIGHT               = 64  // With this, it will check if it is night time (per-dimension). If not night time, the entity will not be able to spawn. (this is the opposite of DAY)

LIGHTLEVEL - This value is used for further checking described above. (default: 0)

mobFilter - This value is a regex string that will be compiled by the mod and then used to filter out certain mobs. The mod will try to match the name of the entity. If matched, it will ignore the entity. (default: "(\bSlime\b)") (the default will filter out normal slimes)

dimensionFilter - This value is a regex string that will be compiled by the mod and then used to filter out certain dimensions. The mod will try to match the name of the dimension. If matched, it will ignore the dimension. The mod will also try to match the dimension id, it will create a string with dimension id added at the end, example: "DIM0" (DIM0, means overworld, it can be minus). If matched, it will ignore the dimension. (default: "(\bThe End\b)|(\bNether\b)") (the default will filter out nether and the end)