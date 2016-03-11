### Installing PHP 7.0 w/o Homebrew in OSX 10.11 aka "El Capitan"

Install php7.0 from http://php-osx.liip.ch/ The command line is:

    $ curl -s http://php-osx.liip.ch/install.sh | bash -s 7.0

This command will install a *packager* in /usr/local/packer and PHP into /usr/local/php5

OS X Server loads it's own custom .conf file before it loads the Apache httpd.conf The server file is located in:

    /Library/Server/Web/Config/apache2/httpd_server_app.conf

When you open this file, you have to comment out this line like so:

    #LoadModule php5_module libexec/apache2/libphp5.so

Then add in the correct path (which should already be installed if you have installed via the http://php-osx.liip.ch/ link):

    LoadModule php7_module /usr/local/php5/libphp7.so

After this modification, my PHP finally loaded the correct PHP installation. That being said, if things go wonky, it may be because OS X is made to work off the native installation of PHP at the time of OS X installation. To revert, just undo the change above.

It might be a good idea to restar the apache server to see the changes and reload the .conf file. The command line in the Terminal is:

    $ sudo apachectl restart

-----

To see all the hidden files in your mac, simply toggle the TRUE | FALSE attribute in the command line:

    $ defaults write com.apple.finder AppleShowAllFiles TRUE, killall Finder