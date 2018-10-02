# OS install and first SSH connection
TODO

# Configuration for remote development
### On NetBeans, for C++ development
1. Configure remote development on NetBeans :
https://netbeans.org/kb/docs/cnd/remotedev-tutorial.html
2. Add libraries : http://www.raspberry-projects.com/pi/programming-in-c/compilers-and-ides/netbeans-windows/adding-libraries.
In the _Other options_, add the following :
    - `-I/usr/local/include` => location of the include files
    - `-L/usr/local/lib` => location of the library files
    - `-lwiringPi` => if you want to use the wiring Pi library
    - `-lpthread` => if you want to use the PWM capabilities of wiringPi

  The entire line is :
  ```
  -I/usr/local/include -L/usr/local/lib -lwiringPi -lpthread
  ```
3. Allowing root access ? It doesn't seem necessary, but just in case : http://www.raspberry-projects.com/pi/programming-in-c/compilers-and-ides/netbeans-windows/creating-a-new-project. `root` password is `mecatro-root`

4. To use the serial port (TXD/RXD) on the RPi, you need to _enable_ it and  _disable the Serial Console_ in raspi-config first.
    - While connected through SSH to the RPi, run `sudo raspi-config`.
    - Then go to _5. Interfacing options_
    - Select _P6 Serial_
    - Say **No** to _Would you like a login shell to be accessible over serial?_
    - Say **Yes** to _Would you like the serial port hardware to be enabled?_
    - Then _Ok_ and _Finish_

Other useful links :
- https://pirobotblog.wordpress.com/2017/03/18/setting-up-netbeans-for-the-raspberry-pi/


### ON CLion, for C++ development
**Doesn't seem to work yet**

https://blog.jetbrains.com/clion/2018/09/initial-remote-dev-support-clion/

1. Install CMake in the RPi, as CLion only supports CMake projects.
```
sudo apt-get install cmake
```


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
