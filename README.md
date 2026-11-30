# aSaaSinator software distribution

Single-file builds of the aSaaSinator desktop shell.

## Run

- Windows: `run.bat` (or double-click `asaasinator.exe`)
- Linux/macOS: `./run.sh` (requires .NET 8 runtime or use the self-contained binary)

## Files

- `asaasinator` — Linux x86-64 binary
- `asaasinator.exe` — Windows x86-64 binary
- `ship.json` — default launch settings
- `run.sh` / `run.bat` — source launchers

## Notes

- API keys are stored in the OS credential vault, never in these artifacts.
- See the source repository for build instructions and the OS image builds.
