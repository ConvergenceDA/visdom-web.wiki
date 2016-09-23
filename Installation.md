# Source

VISDOM-web is a public GitHub repository, released under the GPL V3.0. To clone the source, from your command line, you type:

```sh
$ git clone https://github.com/ConvergenceDA/visdom-web.git
```

This will create a directory called `VISDOM-web` and check out everything you need to run the site.

If  you are an ssh user, you can also use Git over ssh 
```sh
$ git clone git@github.com:ConvergenceDA/visdom-web.git
```

# Dependencies

The site REQUIRES the 64 bit version of Python 2.7.x or Python 3. It has several package dependencies that need to be installed. Once you have Python installed, you can set up the python package manager, pip, and from the VISDOM-web directory run:

```sh
$ sudo pip install -r requirements.txt
```

Or, if you've installed Python from homebrew on a mac, leave off the `sudo`. This assumes that you've added `/usr/local/bin` to your `PATH`.

Ideally these will all install without issues. In practice, each platform has one issue or another getting them installed. If you look through requirements.txt, you will at least get a list of the packages that need to be installed in python and you can work on the ones that fail separately. You will probably need to troubleshoot a couple along the way (i.e. google for Stack Overflow answers to error messages). After fixes, you can re-run the pip install until everything goes through.


# HDF5

You should be able to get everything installed with two commands:

```sh
$ sudo <your-package-manager> install hdf5
$ sudo pip install -r requirements.txt
```
## RedHat 6.2
At least on RedHat 6.2, hdf5 was not a part of the standard yum library of packages. To resolve this, it was necessary to first install RPM forge as documented here:
[http://wiki.centos.org/AdditionalResources/Repositories/RPMForge](http://wiki.centos.org/AdditionalResources/Repositories/RPMForge)
```sh
$ sudo rpm --import http://apt.sw.be/RPM-GPG-KEY.dag.txt
$ wget http://pkgs.repoforge.org/rpmforge-release/rpmforge-release-0.5.3-1.el6.rf.x86_64.rpm
$ sudo rpm -i rpmforge-release-0.5.3-1.el6.rf.x86_64.rpm
$ sudo yum install hdf5 hdf5-devel
$ sudo easy_install h5py
```

## Mac OS X
You'll have to jump through some hoops to get the requirements installed in OS X. First, install [homebrew](http://brew.sh) if you don't have it already:

```sh
$ ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"
```

Then install [HDF5](http://www.hdfgroup.org/HDF5/) via homebrew:

```sh
$ brew install hdf5
```

(Or, if you don't want homebrew, grab a [binary distribution](http://www.hdfgroup.org/ftp/HDF5/releases/hdf5-1.8.7/obtain5187.html).)

Next, install the Python requirements from the project directory. If you're using the system Python bundled with Xcode for Mavericks 10.9.2, use this:

```sh
export CFLAGS=-Qunused-arguments
export CPPFLAGS=-Qunused-arguments
sudo -E pip install -r requirements.txt
```

# Running the server

From the `VISDOM-web` directory, you run 

```sh
$ python VISDOM-server.py
```

To start the server. The console will then be taken over by logging information from the server. This is useful if you are looking for the source of errors.

The server is configured to listen on port 8080, so you should be able to access the site as:
`http://localhost:8080`
