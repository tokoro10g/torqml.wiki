## Installation

### Requirements

* Git
* Qt 5.5 with Qt3D
* Ruby 2.0.0 or later
* [ruby-qml](https://github.com/seanchas116/ruby-qml/) \>= 1.0.0 and its dependencies

Tested on Arch Linux, Ubuntu 14.04 LTS.
Not supporting Windows.

### Linux

#### Install Dependencies

* Install Ruby and git
    * Ubuntu 14.04

        ```sh
        $ sudo apt-get install ruby ruby-dev git
        ```

* Install Qt 5.5  
    Using official Qt Installer is usually a good idea to get the latest version of Qt.  
    "Source Components" is required to use TorQML.  
    ![Installer Options](https://github.com/tokoro10g/torqml/wiki/img/qtinstaller_options.png)
    After that, execute the commands below to set the environment variables to use Qt 5.5. (the location of qmake depends on the installation path)

    ```sh
    $ sudo qtchooser -install opt55 /opt/Qt/5.5/gcc_64/bin/qmake
    $ export $(sed -e 's/"//g' <<< $(QT_SELECT=opt55 qtchooser -print-env))
    ```

* Install ruby-qml (install its dependencies beforehand)
    **Note: Make sure that the environment variables are set.**

    ```sh
    $ gem install qml
    ```

* Install build dependencies (for development)

   ```sh
   $ bundle install
   ```

#### Install TorQML

Before you continue, make sure that the environment variables are set.

```sh
$ gem install torqml
```

You can also build the latest version by yourself.

```sh
$ git clone https://github.com/tokoro10g/torqml.git
$ cd torqml
$ rake install
```

### OS X

TODO: write docs for OS X
