## Installation

### Requirements

* Git
* Qt 5.4 or later
* Qt3D for Qt 5
* Ruby 2.0.0 or later
* [ruby-qml](https://github.com/seanchas116/ruby-qml/) \>= 1.0.0 and its dependencies

Tested on Arch Linux, Ubuntu 14.04 LTS.
Not supporting Windows.

### Linux

#### Install Dependencies

* Install Qt 5, Ruby and git

* Install ruby-qml (install its dependencies beforehand)

    ```sh
    $ gem install qml
    ```

* Install Qt3D
    * Ubuntu 14.04

        ```sh
        $ sudo apt-get install qtdeclarative5-qt3d-plugin
        ```

    * Manual Build (for Qt 5.3 or later)

        ```sh
        $ git clone https://gitorious.org/qt/qt3d.git
        $ cd qt3d
        $ git checkout bdb98ba
        $ qmake && make && make docs
        $ sudo make install
        $ sudo make install-docs
        ```

        Installing documentations is recommended.

* Install build dependencies (for development)

   ```sh
   $ bundle install
   ```

#### Install TorQML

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
