Run the provided build script to compile the shared (`.so`) or static (`.a`) version of the library. When in doubt, go with shared. This requires `gcc` to be installed on your system.

```
chmod +x build-shared
./build-shared
```
You should now find the compiled library in the `lib` subdirectory. Ideally, you would now move this into the appropriate directories on your system. Alternatively, you can place them wherever and temporarily add that path to your library path like so:

```
export LD_LIBRARY_PATH=/path/to/lib/files:$LD_LIBRARY_PATH
```