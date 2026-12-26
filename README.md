# Bridgelings updates

New versions of the Bridgelings magnet program. Each magnet checks `version.txt`
once a day (and from Settings > Check for updates) and installs `firmware.bin`
only if it is newer than what it runs and its SHA-256 matches.

`version.txt`: line 1 = version number, line 2 = SHA-256 of firmware.bin, line 3 = size in bytes.
