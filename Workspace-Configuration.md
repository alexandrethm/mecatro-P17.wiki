# Configuration for remote development
## Preliminary installations (on the raspberry pi)
Don't forget to update packages first with
```
sudo apt update
sudo apt upgrade
```

Then you'll need to install
* the wiringPi library : `sudo apt install wiringpi`
* the dynamixelSDK library, installation is detailed in the IDE configuration of CLion or on their website

If you choose to use CLion, you'll also need to install cmake : `sudo apt install cmake`


## IDE Configuration
### ON CLion, for C++ development
#### Remote development configuration
todo

#### DynamixelSDK install
You should have dynamixelSDK source files in your project directory (inside `libs/dxl_sdk_cpp_source` for example).

* Sync the source folders on your computer with the raspberry pi (for example you can map the project to `/tmp/your_name`)
* Build the library on the RPi
```
cd PATH/TO/PROJECT/libs/dxl_sdk_cpp_source/build
sudo make install
```

The library is now built at 2 locations : 
`/tmp/alex/dxl_sdk_cpp_source/build/linux_sbc` and `/usr/local/lib` (there should be a file named `libdxl_sbc_cpp.so`).

#### BehaviorTree.CPP install
You need to put the library headers ([this folder](https://github.com/BehaviorTree/BehaviorTree.CPP/tree/master/include)) in your project directory, for instance inside the `libs` directory.
You can then include the library in the CMakeLists.txt file, with this line (assuming you've renamed the `
include` directory as `behaviortree_headers`) :
```
include_directories(libs/behaviortree_headers) # location of BehaviorTree headers
```
Then install required libraries (on the raspberry pi)
```
sudo apt-get install libzmq3-dev libdw-dev
```

Now you need to compile the library. On the RPi, download the repository : `git clone https://github.com/BehaviorTree/BehaviorTree.CPP.git` (in any directory ?).
Then compile the library to install it globally
```
cd BehaviorTree.CPP-master
mkdir build
cd build
cmake ..
sudo make install
```

You can now use the BehaviorTree library after including it in your headers files
```
#include "behaviortree_cpp/behavior_tree.h"
using namespace BT;
```

#### CMakeLists.txt
This file allows the project to find the different libraries you use (dynamixel, wiringPi or behaviortree.CPP). In the end, you need to add these lines

```
# Add libraries to the list
# - libdxl_sbc_cpp.so for dynamixelSDK (after installation, the binary should be in /usr/local/lib
# - wiringPi for regular wiringPi utilities
# - wiringPiDev for drivers such as lcd.h
set(PROJECT_LINK_LIBS libdxl_sbc_cpp.so libbehaviortree_cpp_v3.so wiringPi wiringPiDev)
link_directories(/usr/local/lib) # location of the binaries (.so)
include_directories(libs/dxl_sdk_cpp_source/include/dynamixel_sdk) # location of dynamixelSDK headers
include_directories(libs/behaviortree_headers) # location of BehaviorTree headers

# Do not forget to add source files to this list
set(SOURCE_FILES
        src/file_name.cpp
        src/file_name2.cpp
        )

# Link everything to the project
add_executable(test_clion ax12_test_simple.cpp ax12_test_simple.h)
target_link_libraries(test_clion ${PROJECT_LINK_LIBS})
```

***
Following is deprecated


### On NetBeans, for C++ development (difficult workflow with AX12)
1. If you don't have NetBeans yet, you can install the C++ version here :
https://netbeans.org/downloads/

2. Configure remote development on NetBeans ([original tutorial here](https://netbeans.org/kb/docs/cnd/remotedev-tutorial.html), in the _Setting Up the IDE_ section). We will add the RPi as a new host via the ssh protocol, so that when you click _run_, the project will compile on the RPi, and print the output to your computer console.
    - Go to Services, right-click the C/C++ Build Hosts node and select Add New Host : ![add host](https://netbeans.org/images_www/articles/73/cnd/remote-dev/remotedev-add-host.png)

    - Type the hostname : `raspberrypi`, or if it doesn't work, directly the IP address of the RPi, and click Next.
    - Type the login : `pi`, and click Next.
    - When the host is successfully configured, a summary page shows information about the remote host: the platform, hostname, user name to log in, and the tool collections that were found. ![](https://netbeans.org/images_www/articles/73/cnd/remote-dev/remotedev-setup-host-summary.png)
    - For the _Access project files via_ option, **select SFTP** to use secure file transfer protocol to copy the project files to the remote host.
    - Click Finish. In the Services window, the new remote host is shown under the C/C++ Build Hosts node. Expand the node for the new host and you should have one or more tool collections in the Tool Collections list. ![](https://netbeans.org/images_www/articles/73/cnd/remote-dev/remotedev-remote-toolchain.png)
    - In order to run projects on the RPi when you click the green arrow button, you need to edit the _Debug_ (or _Release_, as you want) configuration. For that, click on Debug, and click Customize in the drop-down menu. In the Build section, select the right _Build Host_ : `pi@[hostname]`, where [hostname] is `raspberrypi` or the IP adress you entered earlier.

You should now be able to run a Hello World program.

3. Add libraries ([original tutorial here](http://www.raspberry-projects.com/pi/programming-in-c/compilers-and-ides/netbeans-windows/adding-libraries)). As we will use WiringPi to control the robot, we need to add the required libraries to the configuration options.
    - In the project tab, **right click the project > Properties > Build > Linker > In the 'Libraries' section press the '…' button > Add Option… > Other Option**. You can now add the following line `-I/usr/local/include -L/usr/local/lib -lwiringPi -lpthread` and click Ok.
      - `-I/usr/local/include` => location of the include files
      - `-L/usr/local/lib` => location of the library files
      - `-lwiringPi` => if you want to use the wiring Pi library
      - `-lpthread` => if you want to use the PWM capabilities of wiringPi

4. To use the serial port (TXD/RXD) on the RPi, you need to _enable_ it and  _disable the Serial Console_ in raspi-config first.
    - While connected through SSH to the RPi, run `sudo raspi-config`.
    - Then go to _5. Interfacing options_
    - Select _P6 Serial_
    - Say **No** to _Would you like a login shell to be accessible over serial?_
    - Say **Yes** to _Would you like the serial port hardware to be enabled?_
    - Then _Ok_ and _Finish_

You should now be able to run the TXD/RXD example to transmit/receive characters via these ports !

Other useful links :
- https://pirobotblog.wordpress.com/2017/03/18/setting-up-netbeans-for-the-raspberry-pi/
- http://www.raspberry-projects.com/pi/programming-in-c/compilers-and-ides/netbeans-windows/creating-a-new-project. Allowing root access ? It doesn't seem necessary, but just in case. (Note : on one RPi, I've changed the `root` password to `mecatro-root`).


### On IntelliJ IDEA (Ultimate Edition), for java development
Install Embedded Linux JVM Debugger Plugin for IntelliJ IDEA :
https://github.com/asebak/embeddedlinux-jvmdebugger-intellij

1. Create new empty _Raspberry Pi_ project (we'll use java 1.8). Enter `main.java` as Base Package.
2. Edit the current Run configuration and enter :
    - The RPi IP adress for `Hostname`
    - The user (`pi`) for `Username`
    - The password (`mecatro`) for `Password`
3. Update pi4j library, as only the 1.2-SNAPSHOT version supports RPi 3B+. Download the zip at http://pi4j.com/download.html, unzip it, and replace the `lib` folder in the IntelliJ project. It contains the sources of pi4j-1.2-SNAPSHOT.

**Still missing javadoc inside the IDE**


### On PyCharm (for python development)
https://www.jetbrains.com/help/pycharm/remote-development-on-raspberry-pi.html

1. Create new _Pure Python_ project.
2. Configure the Project Interpreter by adding a new remote one. Choose SSH and specify RPi credentials. **Note : use `/usr/bin/python3` as the interpreter path (otherwise default is python2).**
3. Add a path mapping to synchronize the local directory with the RPi. For exemple take `/Users/john/development/school/mecatro` as Local Path, and `/home/pi/mecatro` as Remote Path.