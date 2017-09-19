VAMAPI 0.1-2.6.2 has several dependencies:

1. Works with VAM 2.6.2

	This version of VAMAPI is untested with earlier versions of VAM and may not work with
newer versions if they change data structures

2. Based on Lumen 5.5

	VAMAPI is build on top of the Lumen PHP framework. This version of VAMAPI is built on
Lumen 5.5. The installation script provided with VAMAPI can install the correct version
of Lumen.

	Lumen 5.5 (and, therefore, this version of VAMAPI) requires:

		PHP >= 7.0
		OpenSSL PHP Extension
		PDO PHP Extension
		Mbstring PHP Extension
	
3. A Web Server

	VAMAPI has been tested in a typical Apache virtual host without difficulties. There is
not reason VAMAPI won't work with Nginx but also in a Laravel Homestead virtual machine.