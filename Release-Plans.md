### PRERELEASE POC: 
- Custom entity able to do tasks at scale
### V1: 
- Spawn chumps via block / menu minecolonies style. Chumps are spawned with a job and can be removed via the same menu.
- Can select from a set of premade jobs that don't require zoning/building
	- tree farmer - cuts down and replants trees
	- farmer - harvests crops &replants
	- miner - mines blocks below some y-level
	- crafter - makes items that are in demand
- Custom jobscan be added via config
- Needs system:
	- food
- Simple task debugger (for development)
- E2E testing tasks
	- [Game Tests - Forge Documentation](https://docs.minecraftforge.net/en/1.18.x/misc/gametest/)
### V2
- Builder job
	- also repairs builds
	- damaged builds no longer function
- Bundled set of schematics
	- job sites for prior jobs
	- housing
		- housing / sleep becomes part of needs
	- town hall
- Can substitute w/ custom schematics
- Zoning
	- simple rectangular selection / placement
		- use an item
		- e.g. if you need a small house you need to place that build somewhere that fits
		- possibility of zoning for multiple builds so expanding is not cumbersome, e.g. housing select large area
		- possibility of zones with dynamic size e.g. farmland.
			- future builds with dynamic size e.g. roads
### V3 
- Schematic editor
- Randomaized variants
### V4
- Job editor
### V5 
- Multiplayer protections
- AI settlements
	- players that are not logged in are in defensive mode ai
- Warfare mechanics
- Trade
### V6
- Support owning multiple colonies
- Long range trade
- Roads
- optional chunk loading?