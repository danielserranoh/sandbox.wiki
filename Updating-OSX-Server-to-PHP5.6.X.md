### Installing PHP5.6.X w/o Homebrew in OSX 10.11 aka "El Capitan" with OSX Server

Install php5.6 from http://php-osx.liip.ch/ To do so, from the Terminal, type the command line:

    $ curl -s http://php-osx.liip.ch/install.sh | bash -s 5.6

This command will install a *packager* in **/usr/local/packer** and the new version of PHP into **/usr/local/php5**. Because the package is installed in a **/usr/local/** folder, the embedded version of PHP is not going to be affected.

OS X Server loads it's own custom .conf file before it loads the Apache httpd.conf The server file is located in:

    /Library/Server/Web/Config/apache2/httpd_server_app.conf

When you open this file, the module of PHP included with OSX is invoked. This line needs to be commented out like so:

    #LoadModule php5_module libexec/apache2/libphp5.so

Then add in the correct path (which should already be installed if you have installed via the http://php-osx.liip.ch/ link):

    LoadModule php5_module /usr/local/php5/libphp5.so

After this modification, PHP will load the correct PHP installation after stoping and reloading apache. To do so go to the Terminal and type:

    $ sudo apachectl stop

    $ sudo apachectl restart


 That being said, if things go wonky, it may be because OS X is made to work off the native installation of PHP at the time of OS X installation. To revert, just undo the change in the *httpd_server_app.conf* file.
