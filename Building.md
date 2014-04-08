# Install the necessary build tools

AutoReviewComments is assembled from sources and made into ready to use userscripts and extensions using the Apache Ant build system. The main tool `ant` and some additional contributed libraries in `ant-contrib` are required to build the extension from source.

## Windows

1. Install the JDK

    Download a copy of latest [JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html) from Oracle and install it. ([screenshot](images/building-download-jdk.png))

    To do so, you need to accept the license agreement. Then you can download the file appropriate for your platform and run it.  ([screenshot](images/building-download-jdk-platform.png))

2. Install Ant

   Download [winant](https://code.google.com/p/winant/) and install it. ([screenshot](images/building-download-winant.png))

   Make sure that the **Ant-Contrib tasks** are selected for installation. ([screenshot](images/building-winant-setup-contrib.png))

   When asked to provide the **Java directory**, provide the path of the JDK installation you performed earlier. In our case, the path of the JDK is `C:\Program Files\Java\jdk1.7.0_51`. ([screenshot](images/building-winant-setup-jdk.png))

3. Install git

   Download [Git for Windows](https://code.google.com/p/msysgit) and install it. ([screenshot](images/building-download-git.png))

4. Install Python

   Download [ActiveState ActivePython 2.7.x](http://www.activestate.com/activepython/downloads) and install it.

## Linux (Arch)

1. Install ant from core.

        pacman -Sy apache-ant

2. Install ant-contrib using your favorite [AUR helper](https://wiki.archlinux.org/index.php/AUR_Helpers) or directly from [this package](https://aur.archlinux.org/packages/apache-ant-contrib/).

        yaourt -Sy apache-ant-contrib

## Linux (Debian)

1. Install all required dependencies to download and build SE-AutoReviewComments.

        sudo apt-get install ant ant-contrib git openjdk-7-jdk python2.7

2. To make sure that ant can find the ant-contrib tasks, create a symlink into the `lib` folder of the ant installation:
 
        sudo ln -s /usr/share/java/ant-contrib.jar /usr/share/ant/lib/ant-contrib.jar

## Mac OS X

1. Install [Homebrew](http://brew.sh/) if you haven't already.

2. Install Apache Ant from the standard formula.

        brew install apache-ant

3. Install ant-contrib using [this (unofficial) package](https://github.com/teras/homebrew-teras/blob/ant-contrib/Library/Formula/ant-contrib.rb).

        brew install https://github.com/teras/homebrew-teras/raw/ant-contrib/Library/Formula/ant-contrib.rb

# Building SE-AutoReviewComments

## Windows

1. Open an instance of **Git Bash**.  ([screenshot](images/building-git-bash.png))

2. Clone the SE-AutoReviewComments git repository, using `git clone https://github.com/Benjol/SE-AutoReviewComments.git`. Substitute the URL of your clone if you have forked it on Github (recommended).  ([screenshot](images/building-git-clone.png))

3. Start the build process by issuing `./build.sh` in the SE-AutoReviewComments folder (NOTE: this may not succeed if you did not go through with the 'reboot' step requested by the winant install). ([screenshot](images/building-ant.png))

## Linux (all) and Mac OS X

1. Grab a copy of the git repository. Substitute the URL of your clone if you have forked it on Github (recommended).

        git clone https://github.com/Benjol/SE-AutoReviewComments.git

1. Build SE-AutoReviewComments using the provided script.

        cd SE-AutoReviewComments
        ./build.sh