-- Copied from the original wiki. Need to be updated

# mysql-connector-c

This repository contains a copy of the mysqlclient library that is compatible with iOS, along with the associated headers. I put this on github because it can be somewhat complicated to get the binary build. However, I'm not a very active user of the library, and it may be outdated. Before the 6.1.6 release of the library it had been a while, and people we're looking to upgrade, but couldn't get it to build. Below is the process I used to build the library; if you are looking to update, please send PRs of the updated library to this repository!

## Building mysqlclient

Before starting, make sure you have cmake installed. I used homebrew to install my version:

```
brew install cmake
```

We'll want to start off by building an Xcode project. This gives us some familiar territory to work in:

```
cmake -G "Xcode" -DCMAKE_OSX_ARCHITECTURES="x86_64"
```

The use of the x86_64 architecture seems required to get the library to build the right i386 and x86_64 symbols, even though we'll be changing how it's built inside the project.

After cmake finishes, open up the project file that it generated, 'LibMySQL.xcodeproj'. Change the target to 'mysqlclient'; we don't care to build anything but the client library.

Click on the project file. Make sure that the project is selected in the left pane, and not one of the targets. Go to Build Settings, and find the Base SDK setting. Change this to "Latest iOS". 

Next, we need to remove the "comp_err" target from getting built. I end up getting `target specifies product type 'com.apple.product-type.tool', but there's no such product type for the 'iphonesimulator' platform` if we try to build right now. "comp_err" doesn't actually seem used by the client library, so we can safely remove it. To get it removed, go to the "GenError" target, then select the Build Phases tab, and remove "comp_err" from the list of Target Dependencies.

For some reason the Xcode Project has a build phase to remove our built library at the end. Lets switch to the "mysqlclient" target, and go to the Build Phases tab. Delete the "CMake PostBuild Rules" phase.

If you tried to build the library now for a simulator it would work, but it would only contain symbols for the 64-bit simulator, which isn't enough to actually deploy the library. We actually need to build two separate libraries and then combine them in the end. We'll start with the simulator library. 

Return to the project's Build Settings. Change the Architectures setting to "Standard". Unfortunately the targets each have their own setting, but they don't really need to, so lets delete the target-level settings. Click on the "zlib" target, then select the Architectures setting, and press the delete key. This will delete the target-level setting, and it will use the project-level setting. Repeat this for "taocrypt", "yassl", "dbug", "strings", "vio", "mysys_ssl", "clientlib", and "mysqlclient".

Next we're going to change our build to use Release builds. Click on on Scheme dropdown on the top left, and go to "Edit Scheme...". Switch the "Build Configuration" to "Release", and click Close.

Then ensure you have a Simulator selected for the build destination, and perform the build! All the dependencies should build and then "mysqlclient". Go to the Log Navigator, and click on the latest build. Scroll to the bottom, and expand "Create universal binary libmysqlclient.a". The last path in here should be where Xcode placed your library. For example:

```
/Users/james/Downloads/mysql-connector-c-6.1.6-src/libmysql/Release-iphonesimulator/libmysqlclient.a
```

Run this path into the file command:

```
file /Users/james/Downloads/mysql-connector-c-6.1.6-src/libmysql/Release-iphonesimulator/libmysqlclient.a
```

And make sure the output looks similar to this:

```
/Users/james/Downloads/mysql-connector-c-6.1.6-src/libmysql/Release-iphonesimulator/libmysqlclient.a: Mach-O universal binary with 2 architectures
/Users/james/Downloads/mysql-connector-c-6.1.6-src/libmysql/Release-iphonesimulator/libmysqlclient.a (for architecture i386):	current ar archive random library
/Users/james/Downloads/mysql-connector-c-6.1.6-src/libmysql/Release-iphonesimulator/libmysqlclient.a (for architecture x86_64):	current ar archive random library
```

This verifies that you have a library with both the i386 and x64_64 architectures in the library.

Next up is the armv7 and arm64 build for installation on real devices. Switch your build destination from the simulator to "Generic iOS Device", and run the build command again. Return to the Log Navigator, scroll to the bottom, and expand "Create universal binary libmysqlclient.a". The last path in here should be where Xcode placed your library for the device. It should be similar to:

```
/Users/james/Downloads/mysql-connector-c-6.1.6-src/libmysql/Release-iphoneos/libmysqlclient.a
```

Run this through the file command and ensure the output is similar to this:

```
/Users/james/Downloads/mysql-connector-c-6.1.6-src/libmysql/Release-iphoneos/libmysqlclient.a: Mach-O universal binary with 2 architectures
/Users/james/Downloads/mysql-connector-c-6.1.6-src/libmysql/Release-iphoneos/libmysqlclient.a (for architecture armv7):	current ar archive random library
/Users/james/Downloads/mysql-connector-c-6.1.6-src/libmysql/Release-iphoneos/libmysqlclient.a (for architecture arm64):	current ar archive random library
```

The last step is merging these two files. Creating a combined file in your current directory would look something like this:

```
lipo /Users/james/Downloads/mysql-connector-c-6.1.6-src/libmysql/Release-iphonesimulator/libmysqlclient.a /Users/james/Downloads/mysql-connector-c-6.1.6-src/libmysql/Release-iphoneos/libmysqlclient.a -create -output libmysqlclient.a
```

Remember, you'll need to change the input libraries to match where they live on your machine.

Lastly, lets check that our created file has the appropriate architectures. Running file on it should look something like this:

```
file libmysqlclient.a
libmysqlclient.a: Mach-O universal binary with 4 architectures
libmysqlclient.a (for architecture i386):	current ar archive random library
libmysqlclient.a (for architecture armv7):	current ar archive random library
libmysqlclient.a (for architecture x86_64):	current ar archive random library
libmysqlclient.a (for architecture arm64):	current ar archive random library
```

Please let me know if you have any trouble going through this process!
