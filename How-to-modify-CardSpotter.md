Thank you for your interest.

Before you begin, clone the CardSpotter repository. [How to clone a repository](https://help.github.com/en/articles/cloning-a-repository)

## To modify anything but the image matching code (cardspotter.wasm)
1. Made the desired changes in the extension folder (MagicCardSpotter)
2. Load the MagicCardSpotter folder as an extension (Chrome on Windows)
	1. Go to chrome://extensions
	2. Enable Developer mode. (checkbox in the upper-right corner)
	3. Click the "Load unpacked extension..." button.
	4. Select the MagicCardSpotter directory.

## To modify the image matching C++
1. Open CardSpotter.sln (Visual Studio 2015)
2. Run the CSTest project to know how many tests should pass and the time it takes. Regression test data is read from the Regression folder.
3. Make the desired changes to the CardSpotterLib project.
4. Run CSTest again to make sure nothing was unintentionally broken (or made significantly slower).
5. To actually build the image matching WebAssembly used by the extension - keep reading.

## To actually build the image matching WebAssembly used by the extension (cardspotter.wasm)
1. Install Windows Subsystem for Linux - Ubuntu using the instructions here: https://docs.microsoft.com/en-us/windows/wsl/install-win10
2. From the Linux command line install python 2.7.
	1. sudo apt update
	2. sudo apt upgrade
	3. sudo apt install python2.7
3. Download [Emsdk 1.38.21 and OpenCV 4.0.1 with prebuilt dependecies](https://drive.google.com/open?id=1yX-rDAqLdsOB1eRgUq45K8qBhxwGgWOo) and extract them to the Code directory.
4. From the Linux command line in the Code directory run ./buildwasm.sh this will replace the cardspotter.wasm and cardspotter.js in the MagicCardSpotter directory.



## To update the database (magic.db)
1. Open CardSpotter.sln (Visual Studio 2015)
2. Run the CSDB project
3. Move the magic.db file created in the root directory to the MagicCardSpotter exention directory
