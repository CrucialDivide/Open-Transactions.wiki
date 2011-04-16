[[Install]] notes for Open Transactions: OpenSSL 1.0.0

**Note: If you are concerned about changing your machine configuration and version of OpenSSL, that's fine, you can leave OpenSSL 0.9.8 as your system version, and install a separate build of OpenSSL 1.0.0d specifically for Open Transactions to use:**  
<pre><code>
1) Download openssl 1.0.0 and put it in a folder called "openssl". 
2) Build it however appropriate for your system, but do NOT install it.
3) Make sure this "openssl" folder is in the same parent folder as your "Open-Transactions" folder is.
3) Use the DSP=1 build option when building OT, and OT will know to look in the "../openssl" folder for OpenSSL 
(instead of using /usr/lib/whatever like it normally would.)
</code>
</pre>

For more specific instructions, for various platforms:

<pre><code>
From the install instructions for [[Mac/LINUX/FreeBSD|https://github.com/FellowTraveler/Open-Transactions/blob/master/INSTALL-Mac-Linux-FreeBSD.txt]]:

	* To check current version of OpenSSL:  openssl version

	* To upgrade on Mac:    sudo port install openssl
	  If that doesn't work: sudo port install openssl-devel

	* On Linux: 
		wget http://www.openssl.org/source/openssl-1.0.0d.tar.gz
		tar -xf openssl-1.0.0d.tar.gz
		cd openssl-1.0.0d
		./config
		make
		sudo make install

	* On FreeBSD (as root):  cd /usr/ports/security/openssl/ && make install clean

        * On Ubuntu 10.x:  note: Ubuntu does not currently have packages for OpenSSL 1.0.x .  
              [[Based on this thread|http://ubuntuforums.org/showthread.php?t=1478303]] you can try this:
		./config --prefix=/usr
		./sudo make
		./sudo make install

		openssl version
		( it should say OpenSSL 1.0.0.x )

        * For 64bit Linux you need to config with
		./config shared -fPIC

		(you also need to compile all the sources with the -fPIC switch)


For Windows:  [[Windows Instructions incl. OpenSSL|https://github.com/FellowTraveler/Open-Transactions/blob/master/INSTALL-Windows.txt]]
</code></pre>

[[Install]] notes
