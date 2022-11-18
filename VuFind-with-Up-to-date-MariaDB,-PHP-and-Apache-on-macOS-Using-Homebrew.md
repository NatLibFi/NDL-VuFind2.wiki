# Installation

These instructions are quite generic, but there are a couple of notes for VuFind configuration. 

01. Install XCode command line tools:

	    xcode-select --install
	
02. Install Homebrew:

        /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
   
03. Install dependencies:

        brew install openssl
    
04. Install and start MariaDB:

        brew install mariadb
        brew services start mariadb

	Note that by default you can use mysql without a username and password. However, you need to create a suitable account for VuFind. For example to create a database and account for VuFind, start **mysql** and execute the following commands (adjust paths as necessary):

        create database vufind;
        use vufind;
        source src/NDL-VuFind2/module/VuFind/sql/mysql.sql
        source src/NDL-VuFind2/module/Finna/sql/mysql.sql
        grant all on vufind2.* to `vufind`@`localhost` identified by 'password';
        flush privileges;
        exit
        
05. Install Apache and setup directories:

        brew install httpd
        sudo mkdir /usr/local/var/www    
        sudo mkdir -p /usr/local/var/run/httpd    
        sudo chmod 777 /usr/local/var/run/httpd
    
    Logs will be in usr/local/var/log/httpd, configuration in /usr/local/etc/httpd.

06. Install php 7.4.x:

        brew install php@7.4
    
    And/or PHP 8:

        brew install php
    
    You can always switch between versions (remember to change the version Apache uses as well, see further below):

        brew unlink php; brew link php@7.4
        brew unlink php; brew link php@8

07. Install additional PHP modules (e.g. xdebug, memcached, xhprof). Make sure to do this for all PHP versions you use:

        pecl install xdebug

    If you encounter "fatal error: 'pcre2.h' file not found", try the following (verify the homebrew installation directory):

        CPPFLAGS="-I/opt/homebrew/include" pecl install xhprof

08. Add the following additional PHP configuration to /usr/local/etc/php/[version]/conf.d/local.ini:

        memory_limit = 2048M
        error_reporting = E_ALL
        display_errors = On
        sendmail_path = "env -i /usr/sbin/sendmail -t -i"    
        date.timezone = "Europe/Helsinki"
        error_log = /Users/[your id]/Library/Logs/php_errors.log

        [XDebug]
        xdebug.mode=debug
        xdebug.start_with_request=yes
        xdebug.client_host=127.0.0.1
        xdebug.client_port=9003
        xdebug.show_exception_trace=0
        xdebug.log=/dev/null

09. Copy VuFind's local/httpd-vufind.conf.sample to /usr/local/etc/httpd/extra/httpd-vufind.conf and modify the paths in it accordingly.
	
10. Modify Apache config file /usr/local/etc/httpd/httpd.conf and add the following at the end of the file:

        LoadModule rewrite_module lib/httpd/modules/mod_rewrite.so
        #LoadModule php7_module /usr/local/opt/php@7.4/lib/httpd/modules/libphp7.so
        LoadModule php_module /usr/local/opt/php@8.0/lib/httpd/modules/libphp.so

        AddType application/x-httpd-php .php .phtml     

        <IfModule dir_module>
            DirectoryIndex index.php index.html
        </IfModule>
 
        Include /usr/local/etc/httpd/extra/httpd-vufind.conf
    
11. Start Apache:

        brew services start httpd
    
12. Check log for any startup errors:

        tail /usr/local/var/log/httpd/error_log

## Notes    
    
Remember to restart Apache if you change PHP configuration:

    brew services restart httpd
    
Services started with `brew services` are automatically restarted when the system starts.

## Optional Features

### Memcached Support

1. Install prerequisites:

        brew install autoconf pkg-config libmemcached memcached zlib

2. Install memcached with pecl:

    For Apple Silicon:

        Run the following command, and enter `/opt/homebrew/opt/zlib` when it asks for zlib location:

        PKG_CONFIG_PATH="/opt/homebrew/opt/zlib/lib/pkgconfig" pecl install memcached

    For Intel silicon:

        Run the following command, and enter `/usr/local/opt/zlib` when it asks for zlib location:

        PKG_CONFIG_PATH="/usr/local/opt/zlib/lib/pkgconfig" pecl install memcached
   