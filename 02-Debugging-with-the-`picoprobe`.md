## Debugging in `VSCode`

`VSCode` contains a handy debugging menu for testing and walking through ("stepping through") a `C` or `Assembly`-language program. In this course, when you open the `Debugging` tab, a test should be configured for you. On your `Hello, Blinky` assignment, you will be asked to make a small change to a file in the `.vscode` directory in order to make your specific machine configuration work with the test.

![image](https://github.com/allegheny-college-cmpsc-200-fall-2023/course-materials/assets/1552764/1454facb-346c-409c-8140-38e67b802761)

To run the test, click the ![image](https://github.com/allegheny-college-cmpsc-200-fall-2023/course-materials/assets/1552764/b4b04cc3-c152-4281-b6b1-c05a5ca4f201) button at the top of the `Debug` window.

This will run the program through `CMake`, a build system tool you installed during your system configuration _and_ should send the open program to the `picoprobe`, and _then_ the host Raspberry Pi Pico W device.
