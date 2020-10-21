_The following information applies to the second edition of Simple Bipods._

If you're a custom weapon developer, and you want to make your bipod-equipped weapons work with Simple Bipods, you'll need to include tweak data for bipod stances.

## In BeardLib
You can use the following code template in your `Weapon` element:
```xml
<stance>
	<bipod>
		<shoulders translation="x y z" rotation="x y z w"/>
	</bipod>
</stance>
```
Fill in `"x y z"` and `"x y z w"`. (Here rotation is represented by a quaternion.)

Example:
```xml
<Weapon>
	<stance>
		<bipod>
			<shoulders translation="-10.75 20 -5.5" rotation="-0.00073613 0.00548225 0.00261384 -0.999981"/>
		</bipod>
	</stance>
</Weapon>
```

## In Lua
You can hook `PlayerTweakData:_init_new_stances()` and use the following code template:
```lua
self.stances.weapon_id.bipod.shoulders.translation = Vector3(x, y, z)
self.stances.weapon_id.bipod.shoulders.rotation = Rotation(yaw, pitch, roll)
```
Fill in `weapon_id`, `x`, `y`, `z`, `yaw`, `pitch` and `roll`.

Example:
```lua
Hooks:PostHook(PlayerTweakData, "_init_new_stances", "unique_identifier", function (self)
	self.stances.m60.bipod.shoulders.translation = Vector3(-10.75, 20, -5.5)
	self.stances.m60.bipod.shoulders.rotation = Rotation(-0.3, 0.086, -0.628)
end)
```
