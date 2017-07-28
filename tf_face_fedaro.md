# Setup tf_face project in Fedaro

## History

|Editor|Modified On| Comments|
|-|-|-|
|baikangwang|07/14/2017|Initial|

## Initial Machine

### Install git

```bash
sudo dnf install git
```

### Check python

```bash
sudo dnf instal python
python
```

### Install pip

```bash
# Then ensure have the latest version and if not, upgrade it
pip install -U pip
# Install if hasn't been there
sudo dnf install python-pip
```

## Install tensorflow

```bash
pip install -U --user tensorflow
```

## Initial Project

### clone codes from github

```bash
~$ git clone https://github.com/baikangwang/tf_face.git
```

### Install libs

```bash
~$ cd ~/tf_face/tf/face_extract
~$ sudo pip install -r requirements.txt
~$ cd ~/tf_face/tf/web
~$ pip install -t lib -r requirements.txt
```

## Initial tensorflow serving

### Install Bazel (binary installer)

The binary installers are on Bazel's [GitHub releases page](https://github.com/bazelbuild/bazel/releases).

The installer contains the Bazel binary and the required JDK. Some additional libraries must also be installed for Bazel to work.

1. Install required packages
    ```bash
    sudo dnf install pkgconfig zip gcc-c++ zlib-devel unzip
    ```
1. Download Bazel
    Go to Bazel's [GitHub releases page](https://github.com/bazelbuild/bazel/releases).

    Download the binary installer `bazel-0.5.x-installer-linux-x86_64.sh`. This installer contains the Bazel binary and the required JDK, and can be used even if JDK is already installed.

    Note that two other versions of the installer exist:
    * bazel-0.5.x-without-jdk-installer-linux-x86_64.sh: version without embedded JDK 8. Only use this installer if you already have JDK 8 installed.
    * bazel-0.5.x-jdk7-installer-linux-x86_64.sh: last release compatible with JDK 7.
1. Run the installer
    ```bash
    $> chmod +x bazel-0.5.2-installer-linux-x86_64.sh
    $> ./bazel-0.5.0-installer-linux-x86_64.sh --user
    ```
    The `--user` flag installs Bazel to the `$HOME/bin` directory on your system and sets the .bazelrc path to `$HOME/.bazelrc`. Use the `--help` command to see additional installation options.

1. Set up your environment

    If you ran the Bazel installer with the `--user` flag as above, the Bazel executable is installed in your `$HOME/bin` directory. It's a good idea to add this directory to your default paths, as follows:
    ```bash
    echo "source /home/bkwang/.bazel/bin/bazel-complete.bash" > ~/.bashrc
    export PATH="$PATH:$HOME/bin"
    ```
    You can also add this command to your ~/.bashrc file.

    Once installed, you can upgracdde to a newer version of Bazel with:
    ```bash
    sudo dnf upgrade bazel
    ```

## Install gRPC

You can find the installation instructions here.

### From PyPI

If you are installing locally...

```bash
 pip install grpcio
```

Else system wide (on Ubuntu)...

```bash
sudo pip install grpcio
```

n.b. On Windows and on Mac OS X one must have a recent release of pip to retrieve the proper wheel from PyPI. Be sure to upgrade to the latest version!

## Install Packages

To install TensorFlow Serving dependencies, execute the following:

```bash
sudo dnf update && sudo dnf install -y \
        make automake gcc gcc-c++ kernel-devel \
        curl \
        libcurl \
        git \
        freetype-devel \
        libpng12-devel \
        zeromq-dev \
        pkgconfig \
        python-devel \
        python-numpy \
        python-pip \
        swig \
        zip \
        zlib-devel
```

> **the Fedora equivalent of the Debian build-essential package**

<https://unix.stackexchange.com/questions/1338/what-is-the-fedora-equivalent-of-the-debian-build-essential-package/259039>

The closest equivalent would probably be to install the below packages:

```bash
su -
yum install make automake gcc gcc-c++ kernel-devel
```

However, if you don't care about exact equivalence and are ok with pulling in a lot of packages you can install all the development tools and libraries with the below command.

```bash
su -
yum groupinstall "Development Tools" "Development Libraries"
```

> **software-properties-common**

The  `software-properties-common` is a package for managing packages installed with `Apt`, so since CentOS uses `Yum`, it's irrelevant anyway.

## Clone TansorFlow Serving

### clone

```bash
git clone --recurse-submodules https://github.com/tensorflow/serving
```

### config

```bash
cd tensorflow
./configure
cd ..
```

### build

To build the entire tree, execute:

```bash
bazel build tensorflow_serving/...
```

Binaries are placed in the bazel-bin directory, and can be run using a command like:

```bash
bazel-bin/tensorflow_serving/model_servers/tensorflow_model_server
```

To test your installation, execute:

```bash
bazel test tensorflow_serving/...
```
