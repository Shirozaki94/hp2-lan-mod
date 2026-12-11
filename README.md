# Hot Pursuit 2 LAN mod

Source for the experimental PC 242 LAN mod, revision r39. It adds native AI racers, civilian traffic, police and synchronized radio. In a two-player LAN Single Race, each PC simulates two patrol cars and two reserves and sends their poses to the other PC. The race uses a 16-vehicle budget with two pilots, three bots, eight police cars and three civilian cars.

The mod runs on Windows against the identified 32-bit PC 242 build. It uses Python 3.10 or later and its standard library. The source checkout requires a local test copy of the game and a separate LAN configuration. See [Testing on two PCs](docs/TESTING.md) for setup, launch and what to capture. See [Implementation and open questions](docs/IMPLEMENTATION.md) for the architecture and remaining investigations.

| File | Purpose |
| --- | --- |
| `Mod/trace_hp2_race_setup.py` | Native game integration, race setup, replication and diagnostics |
| `Mod/lan_vehicle_sync.py` | Authenticated UDP replication, event delivery and pose interpolation |
| `Mod/capture_hp2_crash.py` | Windows process debugger and JSONL exception capture |
| `Mod/lan_tools.py` | Configuration, UDP connectivity test and race reports |
| `HP2LanLauncher.cs` | Source of the optional Windows launcher for a portable install |
