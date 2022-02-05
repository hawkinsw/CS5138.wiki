Post Tips and Tricks Here!

# Gradescope, build.sh, and Python
Gradescope extracts your submitted `vapid.zip`, runs `build.sh` (if present) then launches into running tests - all beginning with `./vapid`.

If you get absolutely no output from Gradescope, it is because it failed to find the `vapid` executable. You only get output from execution of `vapid`, not `build.sh`!

**It MUST be an executable file**. Thankfully, you can rename your python file to just `vapid` to be sufficient. **Messing with PyInstaller is not worth it!**

For Python users, you will be happy to learn that both Python 2 and 3 are accessible and that pip is already installed for each.

**To avoid frustrations of not getting any output at all from Gradescope, don't over-complicate your build process.**

Don't bother trying to pipe your dependency installations through `yes` or use flags like `--quiet` unless you're really certain some sort of interactive prompt is tripping it up.

This sample build.sh should be sufficient for any Python users:
```bash
## Gather Dependencies
# Install <whatever>
pip3 install example-module-1 example-module-2
# (use pip instead of pip3 if you are on Python 2)


## Prepare Executable
# Make accessible to current directory so executable is found
mv source/* ./

# Rename for Gradescope to find it
mv your-main-python-file.py vapid

# Set the executable bit
chmod +x vapid
```

## PyInstaller
If you're planning to use PyInstaller to generate the single file executable binary and would like to get rid of all the excess generated files, the following build script format can be used:
```
#!/bin/bash

# Verify the install of a required bootloader for PyInstaller
apt-get -y update
apt-get -y install zlib1g-dev

# Install PyInstaller (and any other external modules you may need)
pip3 install pyinstaller <any extra modules you may need>

# Generate packaged executable in the same directory as your vapid.py
pyinstaller --clean -F --distpath ./ vapid.py

# Clean up the excess build files
rm -r ./build
rm vapid.spec
```
**Note:** If you are testing this build script on your host machine, you will need to run the build.sh file with `sudo`, but GradeScope will automatically execute the script as a root user.