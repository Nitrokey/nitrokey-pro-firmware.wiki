# Welcome to the nitrokey-pro-firmware wiki!

## Issues
If you think you have spotted an issue please report it here, including device's model, version, operating system family with version and GPG2 version (if related).

### Taking GPG2 logs

If you are unable to generate keys under GPG2 or some other action is not working properly it is possible some bug was introduced lately. It would be best to create a log file. Please follow these steps to do so:
 
0. **!!! Set your admin and user PINs to default !!!** to not disclose your original PINs.
1. Copy [scdaemon.conf.txt](https://github.com/Nitrokey/nitrokey-pro-firmware/files/864162/scdaemon.conf.txt) to `~/.gnupg/scdaemon.conf` and correct the absolute path there to match own user home directory. If any config is already there please backup it and swap with this one.
2. Kill old `scdaemon` with `pkill scdaemon`.
3. Do not-working scenario - generate 4096 keys as usual .
4. Run step 2 again so the log file will not be appended with unneeded information by running `scdaemon` in the background.
5. Undo changes from step 1 - rename/delete or swap `scdaemon.conf` with the backup, so log files will not be generated during day-to-day use.
6. Attach the log file `scdaemon.log` in a comment (as a file) to the existing issue or create a new one if it was not registered before.

The log file will be sent further to GPG team.