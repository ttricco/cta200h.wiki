# CTA200 2017 Computing Information

Welcome to the CITA Computing Course 2017! If you do not already have a CITA account, a course account is assigned to you and a sheet with your username and password should accompany this instruction. Below is some information to get you started with the CITA computing resources.

For more information, please visit the CITA Wiki at [http://wiki.cita.utoronto.ca/]()

## Access CITA Computing System from a Computer in SSH561

A server is assigned to you based on where you are seated according to this diagram:

						         ----------
						         | podium |
						         ----------
						    ------------------------
						    |        |        |Door|
						    |        |        |-----
						    | cosmo1 | cosmo2 |
						    |        |        |
						    |        |        |
						    -------------------
						    |        |        |
						    |        |        |
						    | cosmo1 | cosmo2 |
						    |        |        |-----
						    |        |        |Door|
						    -----------------------



1. Go to "Search files & programs", type "cygwin" to open a "**Cygwin64 Terminal**" and enter the following, replacing [server] and [username] with your assigned server -- **cosmo1**, **cosmo2**, **cosmo3** or **cosmo4** and username.

    `ssh -g -L5912:[server]:5912 [username]@gw2.cita.utoronto.ca`

    - If prompt "Are you sure you want to continue connecting (yes/no)?", type "yes".
    - **NB**: This terminal needs to remain open in order to maintain connection to the CITA system.
2. Go to "Search files & programs", type "vnc" to open the "**VNC Viewer**", enter the following then click "Connect".

    `localhost:12`
3. A new window with graphic desktop should pop up. Enter your CITA or course username and password to log in.
4. Press **F8** to toggle full screen mode.
5. Make sure you **log out** and **kill the ssh session** (type "exit" in the Cygwin prompt) when you leave the
computer.


The same commands also work on your personal computer. You just need to install a vnc client, for example TigerVNC or RealVNC for Mac and OpenVNC for Linux.

## Change password

On the `cosmoN` desktop open a terminal and do the following:

```
/cita/local/bin/passwd
# enter old password
# enter new password and confirm
exit
```

**Please destroy the sheet of paper with username and password after password change.**


## Software Environment -- modules

CITA servers run Linux CentOS 6 and come with the usual compilers (gcc, gfortran, icc, ifort), python, scientific
software including Matlab, Mathematica (limited number of licenses), IDL, and libraries such as OpenMPI, fftw, gsl and much more. Multiple versions of most libraries exist according to need and are activated using the **modules** environment. For example, to view the available modules type:

`module avail`

and to load a particular set of modules type e.g.,

`module load gcc/6.3.0 openmpi/2.0.1-gcc-6.3.0`

This would load version 6.3.0 of the gnu compilers along with the OpenMPI libraries and compilation wrappers
for parallel programmes. Type `module` alone to see the various options available with the module command.

For **Python**, the current latest version on our system is 2.7.13. New python programs should be developed with the latest Python interpreter and Python modules to keep up with bug-fixes.

To load this version of Python, type

`module load gcc/5.4.0 python/2.7.13`

Please refer to article "[Using and Developing with Python](http://wiki.cita.utoronto.ca/mediawiki/index.php/Using_and_Developing_with_Python)" in the CITA wiki for instructions on installing Python modules on your own.

# Remove lock from running firefox process

Firefox cannot run on multiple sessions. If you exit a VNC session while firefox is still running, the next time you connect to VNC and start firefox you may encounter the error "firefox is already running". The first thing you need to do is to find the running firefox process and terminate it.

`ps aux | grep $USER.*firefox | grep -v grep | awk '{print $2}' | xargs kill -9`

You may want to run this on all cosmoN servers you connected to before.

If this doesn't work you may need to manually remove the lock files left by previous instances of firefox.

`cd ~/.mozilla/firefox/[Profile name]/` where [Profile name] is a random looking string followed by '.default-' and a numerical sequence. Then remove two files 'lock' and '.parentlock'

`rm lock .parentlock`