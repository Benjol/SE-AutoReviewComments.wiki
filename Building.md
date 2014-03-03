# Building SE-AutoReviewComments
## Windows
### Installing the JDK
1. Download a copy of latest [JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html) from Oracle and install it.

    ![](images/building-download-jdk.png)

    To do so, you need to accept the license agreement. Then you can download the file appropriate for your platform and run it.
    ![](images/building-download-jdk-platform.png)

### Installing Ant 
1. Download [winant](https://code.google.com/p/winant/) and install it. 

    ![](images/building-download-winant.png)

2. Make sure that the **Ant-Contrib tasks** are selected for installation.

    ![](images/building-winant-setup-contrib.png)

3. When asked to provide the **Java directory**, provide the path of the JDK installation you performed earlier. In our case, the path of the JDK is `C:\Program Files\Java\jdk1.7.0_51`.

    ![](images/building-winant-setup-jdk.png)

### Installing git
1. Download [Git for Windows](https://code.google.com/p/msysgit) and install it.

    ![](images/building-download-git.png)

### Building
1. Open an instance of **Git Bash**.

    ![](images/building-git-bash.png)

2. Clone the SE-AutoReviewComments git repository, using `git clone https://github.com/Benjol/SE-AutoReviewComments.git`

    ![](images/building-git-clone.png)

3. Start the build process by issuing `ant` in the SE-AutoReviewComment folder.

    ![](images/building-git-ant.png)