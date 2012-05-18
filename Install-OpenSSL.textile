Click to go back to the [[OT install notes|Install]].
[Click here for the Troubleshooting notes.](https://github.com/FellowTraveler/Moneychanger/wiki/Troubleshooting)

For more specific instructions, for various platforms:

<pre><code>
From the install instructions for [[Mac/LINUX/FreeBSD|https://github.com/FellowTraveler/Open-Transactions/blob/master/INSTALL-Mac-Linux-FreeBSD.txt]]:

	* To check current version of OpenSSL:  openssl version

	* To upgrade on Mac:    sudo port install openssl
	  If that doesn't work: sudo port install openssl-devel

	* OpenSSL on Linux: 
NOTE for 64-bit Linux: MAKE SURE you configure OpenSSL explicitly for 64-bit and for shared binaries, THEN re-build it. (OpenSSL does not come built with those options by default, on 64bit Linux.)
Again: For 64-bit Linux, run: "./configure -m64 shared" in the openssl folder BEFORE building OpenSSL 1.0.0, and then it should work when you build and run Open-Transactions.)
		wget http://www.openssl.org/source/openssl-1.0.0i.tar.gz
		tar -xf openssl-1.0.0i.tar.gz
		cd openssl-1.0.0i
		./config   (SEE NOTE ABOVE: for you, this might be: ./configure -m64 shared)
		make
		sudo make install


	* On FreeBSD (as root):  cd /usr/ports/security/openssl/ && make install clean

        * On Ubuntu 10.x:  note: Ubuntu does not currently have packages for OpenSSL 1.0.x .  
              (See Linux instructions above.)
		[[Based on this thread|http://ubuntuforums.org/showthread.php?t=1478303]] you can try this:
		./config --prefix=/usr
		./sudo make
		./sudo make install

		openssl version
		( it should say OpenSSL 1.0.0.x )

        * For 64bit Linux you need to config OpenSSL (before building it) with:
		./config shared -fPIC

		(you also need to compile all other sources with the -fPIC switch. Though OT itself already uses it automatically, when appropriate, there's no guarantee for the other libraries, such as OpenSSL.)


For Windows:  [[Windows Instructions incl. OpenSSL|https://github.com/FellowTraveler/Open-Transactions/blob/master/INSTALL-Windows.txt]]
</code></pre>


**Note: If you are concerned about changing your machine configuration and 
version of OpenSSL, that's fine, you can leave OpenSSL 0.9.8 as your system 
version, and install a separate build of OpenSSL 1.0.0i specifically for 
Open Transactions to use:**  
<pre><code>
1) Download openssl 1.0.0 and put it in a folder called "openssl". 
2) Build it however appropriate for your system, but do NOT install it.

NOTE: If you are using 64-bit Linux, and if you plan on using the OT API, then you most likely 
want to configure OpenSSL in SHARED MODE before building OpenSSL, (OpenSSL will not be built in 
this manner by default, on your system.) If you fail to do this, then you will get -fPIC errors 
when trying to build OT. See the troubleshooting document for full instructions.

3) Make sure the new "openssl" folder (steps 1/2) is in the same parent folder as your 
"Open-Transactions" folder is. So if you type 'ls', then you will see the openssl folder 
and the Open-Transactions folder sitting side-by-side.
4) ALSO add a symbolic link INSIDE the Open-Transactions folder, which points back to the 
same openssl folder. Like this:  cd Open-Transactions && ln -s ../openssl .
5) Use the DSP=1 build option when building OT, and OT will know to look in the '../openssl' 
folder for OpenSSL (instead of using /usr/lib/whatever/openssl like it normally would.)
</code>
</pre>


Click to go back to the [[OT install notes|Install]].
[Click here for the Troubleshooting notes.](https://github.com/FellowTraveler/Moneychanger/wiki/Troubleshooting)

