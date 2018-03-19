This mod draws an image with text "It works! ---->" when the repair skill icon is displayed on screen.

Download: https://drive.google.com/open?id=1tdzAxmLqZojuGqMAryUZnlUjgeIh0pRp

Here is the entire source code the mod:
```lua
local function init(self)
	local itworks=sdl.surface(self.resourcePath.."itworks.png")
	local repairIcon=sdl.surface(self.resourcePath.."repair.png")
	function frameHook(screen)
		if repairIcon:wasDrawn() then
			screen:blit(itworks,nil,64,430)
		end
	end

	drawHookPilots = sdl.drawHook(frameHook)
end

local function load(self,options,version)

end

return {
	id = "C_DrawTest",
	name = "Draw Test",
	version = "1.0.0",
	requirements = {},
	init = init,
	load = load,
}
```