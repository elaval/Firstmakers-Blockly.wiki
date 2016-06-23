Firstmakers-Blockly is a basically a web page but it can not run from a web server since it needs to call nodejs modules for the communication with physical boards. It is designed to be run with nwjs (formerly node-webkit), which is a runtime App based on Chromium for embedding web sites while allowing to run nodejs modules (the best of both world).

You can download the nwjs version for your platform directly from http://nwjs.io and place firstmakers code in the appropriate place.

But **before installing/running your app you need to install the appropriate javascript libraries***:

Firstmakers-Blockly uses a series of javascript and css libraries (for example AngularJS, query, d3js, bootstrap and others), and a few nodejs modules (browser-serialport & firmata).

Once you clone the code from the github repository, you need to install the libraries and modules using bower & npm package managers (you need to have bower & npm installed).

    $ git clone https://github.com/elaval/Firstmakers-Blockly.git code
    Cloning into 'code'...
    remote: Counting objects: 897, done.     remote: Compressing objects: 100% (56/56), done.
    remote: Total 897 (delta 21), reused 0 (delta 0), pack-reused 839
    Receiving objects: 100% (897/897), 11.60 MiB | 3.63 MiB/s, done.
    Resolving deltas: 100% (386/386), done.
    Checking connectivity... done.
    $ cd code
    $ bower install
    (...)
    $ npm install
    (...)

If everything went well, all required libraries and modules will be installed in code/bower_components and code/node_modules

WARNING:  the installation of some node modules (particularly serialport which is used by firmata) must be installed in each platform.  The modules you install on a Mac will not necessarily work on Windows or Linux, so you will need to do the installation in each platform (or maintain a copy of the node_modules for each platform).

Once you have your code folder ready, you must place it in the right place for nwjs to recognise it.

On Windows and Linux
- put your code in a folder named package.nw and place it in the same folder of NW.js binaries (where nw or nw.exe is located)

On Mac
- Put your code in a folder named app.nw in nwjs.app/Contents/Resources/


## Using nwjs-builder
nwjs-builder is a handy tool that automates the process of downloading the right version of nwjs for the required platforms an placing the code in the right place.

If we want to create a package for 

Error: Cannot find module 'babel-runtime/helpers/toConsumableArray'

You might need to install babel-runtime

    npm install babel-runtime --save