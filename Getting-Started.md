# Preparing the Programming Environment
The practical assignments should be solved with C++ or Python. In this assignment you will set up your programming environment and prepare for the upcoming assignments.

## Sensor Cube Repository
Clone the repository [https://github.com/JMUWRobotics/sensorcube](https://github.com/JMUWRobotics/sensorcube) using _git_, which includes documentation and example code for the Sensor Cube.

Clone the repository:

`    $ git clone https://github.com/JMUWRobotics/sensorcube.git`

Alternatively, download the main branch as a ZIP-File from [https://github.com/JMUWRobotics/sensorcube/archive/refs/heads/main.zip](https://github.com/JMUWRobotics/sensorcube/archive/refs/heads/main.zip).

## Configuration
In the root directory is a configuration file _config.json_. In the Kerbal Space Lab you do not need to edit this file. If you use the Sensor Cube with another PC, please make sure to set _serial\_port_ (typically _/dev/ttyACM[0-9]_ on Linux or _COM[1-9]_ on Windows) and the correct _camera\_index_ for the stereo camera.

_config.json_
```
    {
        "serial_port" : "/dev/ttyACM0",
        "serial_baudrate" : 921600,
        "camera_index" : 0,
        "camera_width" : 1600,
        "camera_height": 800
    }
```

The Python examples load this file relative to the _*.py_ source files. For the C++ examples CMake sets the path relative to the project source dir and bakes the path in the executables.

## Access Rights of the Serial Port on GNU/Linux
This section is not necessary to complete if you are using the lab computers.

On GNU/Linux make sure that you have access rights for the serial device (typically _/dev/ttyACM[0-9]_) of the Arduino in the Sensor Cube. On GNU/Linux the device will typically have access rights for the group \textit{dialout}. Make sure your user is in the correct group to have access to the serial port.

Check the access rights to _/dev/ttyACM[0-9]_) by running:
```
    $ ls -lah /dev/ttyACM0
```

For example, on Ubuntu the default owner of the device is root with access rights for the group _dialout_:
```
    crw-rw-rw-+ 1 root dialout 166, 0 Apr 25 12:00 /dev/ttyACM0
```

You can add your user _<user\_name>_ to the group _dialout_ by running:
```
    $ sudo gpasswd -a <user_name> dialout
```

Alternatively, the repository includes a udev rule, which grants read and write access to the device for all users:
```
    $ sudo cp udev/99-sensorcube.rules /etc/udev/rules.d/
    $ sudo udevadm control --reload-rules
```

## Alternative 1: Using Python
Set up your Python programming environment.

* Install Python3. On GNU/Linux you can use your favorite package manager to install Python, e.g., on Debian/Ubuntu install the package _python3_
* On GNU/Linux use your favorite package manager to install the Python dependencies, e.g., on Debian/Ubuntu install the packages:\
_python3-opencv, python3-serial, python3-matplotlib, python3-numpy_.\
\
Or, use _pip_ to install the dependencies:
```
    $ pip install opencv-python pyserial matplotlib numpy
```
* Inspect the Python examples in the directory _examples/python_.

## Alternative 2: Using C++
Set up your C++ programming environment.

* Set up your C++ programming environment and compiler, e.g., GCC on GNU/Linux or Visual Studio/MSVC on Windows.
* Install the OpenCV library.\
For image processing we will be using the OpenCV library which is available across platforms. It is recommended to use version 4.5.4 for this exercise. However, any version newer than 4.4.0 should be fine to complete the assignments. Please refer to:\
[https://docs.opencv.org/4.5.4/df/d65/tutorial_table_of_content_introduction.html](https://docs.opencv.org/4.5.4/df/d65/tutorial_table_of_content_introduction.html)\
\
GNU/Linux:\
Use your favorite package manager to install OpenCV, e.g., on Debian/Ubuntu install the package _libopencv-dev_.\
\
Windows:\
You can download the OpenCV binary release from [https://opencv.org/releases/](https://opencv.org/releases/). You need to add the path to the unpacked directory _opencv/build/x64/vc16/bin_ to your System Path, such that the OpenCV DLLs are found.\
\
Of course it is also possible to compile OpenCV yourself or use other ways for the installation as listed in the OpenCV documentation.
* Install the CMake build system.\
\
GNU/Linux:\
Use your favorite package manager to install CMake, e.g., on Debian/Ubuntu install the package _cmake_.\
\
Windows:\
You can download CMake from [https://cmake.org/download/](https://cmake.org/download/).
* All other library dependencies are automatically downloaded by CMake. Inspect the _CMakeLists.txt_ project file.
* Build the C++ examples. The recommended way of building a project with CMake is by doing an out-of-source build.\
This can be done like this:
```
    $ cd examples/cpp
    $ mkdir build && cd build
    $ cmake ..
    $ make
```
If OpenCV is not installed in the standard paths, you might need to set the OpenCV directory:
```
    $ cmake -DOpenCV_DIR=<Path to directory OpenCVConfig.cmake> ..
```
If you are using the OpenCV binary release on Windows, you need to specify the path to the unpacked directory _opencv/build/x64/vc16/lib_.\
\
Different CMake Generators are available, such as Unix Makefiles or Ninja. On Windows CMake can create, for example, Visual Studio project files, NMake, or Unix Makefiles:\
[https://cmake.org/cmake/help/latest/manual/cmake-generators.7.html](https://cmake.org/cmake/help/latest/manual/cmake-generators.7.html)\
\
For example, on Windows you can run from the Visual Studio developer command prompt:
```
    $ cmake -G "NMake Makefiles" ..
    $ nmake
```
* Inspect the C++ examples in the directory _examples/cpp/src_.