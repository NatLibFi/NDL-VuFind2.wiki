# VuFind 3 and Later with MAMPStack on Mac OS X

## Installing MAMPStack and VuFind 3 or Later

Before starting with MAMPStack, retrieve the VuFind code with git to a directory of your choice. Don't put it in the MAMPStack directory as that would make upgrading MAMPStack more difficult. 

1. Download MAMPStack with PHP 7.x directly from Bitnami web site at <http://bitnami.org/stack/mampstack>. **Don't install MAMPStack from App Store** unless you're ready for a world of hurt. 
    
    Use default settings (you may unselect other components but keep PHPMyAdmin unless you want to always use mysql command line tool). Note that MAMPStack is installed in Applications and there is manager-osx application for controlling the services. By default Apache will listen in http://localhost:8080/. 
    
    Here it is assumed the installation directory is /Applications/mampstack, but adjust as necessary.

2. Add the following line as the second line of /Applications/mampstack/apache2/scripts/ctl.sh (for PHP running under Apache) and /Applications/mampstack/use_mampstack (for PHP in terminal):

        export PHP_INI_SCAN_DIR="/Applications/mampstack/php/etc/php.d"

3. Add the following line to the end of /Applications/mampstack/apache2/conf/httpd.conf:

        IncludeOptional conf.d/*.conf

4. Create directory /Applications/mampstack/php/etc/php.d
5. Create directory /Applications/mampstack/apache2/conf.d
6. Add the following settings to /Applications/mampstack/php/etc/php.d/php.local.ini (customize as necessary):

        memory_limit = 2048M
        error_reporting = E_ALL
        display_errors = On
        sendmail_path = "env -i /usr/sbin/sendmail -t -i"    
        date.timezone = "Europe/Helsinki"
        error_log = /Users/[your id]/Library/Logs/php_errors.log
        
        [main function]
        sendmail_path = "env -i /usr/sbin/sendmail -t -i"
        
        [opcache]    
        opcache.enable=0
        
        [XDebug]
        zend_extension="/Applications/mampstack-5.6.15-0/php/lib/php/extensions/xdebug.so"
        xdebug.remote_enable=true
        xdebug.remote_autostart=true
        xdebug.remote_host=127.0.0.1
        xdebug.remote_port=9000
        xdebug.remote_handler=dbgp
        xdebug.show_exception_trace=0
    
7. Copy local/httpd-vufind.conf.sample from VuFind directory to /Applications/mampstack/apache2/conf.d/httpd-vufind.conf
8. Modify the paths in httpd-vufind.conf to point to the VuFind installation directory.
9. Restart Apache e.g. using manager-osx
10. Copy .sample files to their proper names etc. in local/config/finna and local/config/vufind for the basic setup of VuFind and modify at least local/config/vufind/config.ini accordingly (see https://www.kiwi.fi/pages/viewpage.action?pageId=30114779 for internal instructions page)
11. Fix the MAMPStack installation with the following commands (see https://miscandrandom.wordpress.com/2017/02/04/installing-xdebug-or-other-extensions-in-mampstack-7-0-or-7-1/ for more information) in terminal:

        /Applications/mampstack/use_mampstack
        pecl config-set bin_dir    $BITNAMI_ROOT/php/bin
        pecl config-set doc_dir    $BITNAMI_ROOT/php/lib/php/docs
        pecl config-set ext_dir    $BITNAMI_ROOT/php/lib/php/extensions
        pecl config-set php_dir    $BITNAMI_ROOT/php/lib/php
        pecl config-set cfg_dir    $BITNAMI_ROOT/php/lib/php/cfg
        pecl config-set data_dir   $BITNAMI_ROOT/php/lib/php/data
        pecl config-set php_bin    $BITNAMI_ROOT/php/bin/php
        pecl config-set test_dir   $BITNAMI_ROOT/php/lib/php/tests
        pecl config-set www_dir    $BITNAMI_ROOT/php/lib/php/www

        pear config-set bin_dir    $BITNAMI_ROOT/php/bin
        pear config-set doc_dir    $BITNAMI_ROOT/php/lib/php/docs
        pear config-set ext_dir    $BITNAMI_ROOT/php/lib/php/extensions
        pear config-set php_dir    $BITNAMI_ROOT/php/lib/php
        pear config-set cfg_dir    $BITNAMI_ROOT/php/lib/php/cfg
        pear config-set data_dir   $BITNAMI_ROOT/php/lib/php/data
        pear config-set php_bin    $BITNAMI_ROOT/php/bin/php
        pear config-set test_dir   $BITNAMI_ROOT/php/lib/php/tests
        pear config-set www_dir    $BITNAMI_ROOT/php/lib/php/www

        cd $BITNAMI_ROOT/common/lib
        chmod u+w *.dylib
        for i in *.dylib; do install_name_tool -change /bitnami/mampstackSecondDev-osx-x64/output/common/lib/$i $BITNAMI_ROOT/common/lib/$i $BITNAMI_ROOT/php/bin/php.bin; done
        for f in *.dylib; do for i in *.dylib; do install_name_tool -change /bitnami/mampstackSecondDev-osx-x64/output/common/lib/$i $BITNAMI_ROOT/common/lib/$i $f; done; done

12. Install the xdebug extension:

        pecl install xdebug

## Upgrading MAMPStack

1. Stop any services from the previous MAMPStack version.
2. Install the new MAMPStack alongside the old one.
3. Do modifications from steps 2-5, 11 and 12 in the installation instructions to the new version.
4. Copy over files from old MAMPStack's php/etc/php.d/ and apache2/conf.d/ to the new one.
5. Fix any paths in the copied files (e.g. path to xdebug.so).
6. Copy over directory mysql/data from the old one to the new one (overwrite the existing directory in the new version).
7. Start MySQL of the new MAMPStack version.
8. Execute use_mampstack in the new version and run the following command to upgrade the MySQL database (edit the path accordingly and enter your MySQL root password when prompted):

        mysql_upgrade -S /Applications/mampstack/mysql/tmp/mysql.sock -u root -p

8. Reinstall oci8 (see below) if you need it

## Oracle Connection

(Adapted from <https://vufind.org/wiki/installing_the_php_oci_driver_for_oracle>, <https://gist.github.com/gido/5237100>, <http://antistatique.net/blog/2013/03/25/install-php-oracle-oci-extension-11-2-on-mac-os-x-10-8/>, <http://unabletoremember.blogspot.fi/2013/03/mampstack-5322-0-and-oci8-oracle-on-osx.html>)

1. Install Xcode command line tools by running the following command in a terminal:
        
        xcode-select --install
        
    If the installation fails complaining that the software is currently not available from the software update server, here is a direct link for the download: <https://developer.apple.com/downloads/index.action?name=for%20Xcode%20->
        
2. Download MAC OS X x64 versions of Oracle InstantClient packages **basic** and **sdk** from <http://www.oracle.com/technetwork/database/features/instant-client/index.html> (click "See Instant Client downloads" and navigate from there on). 
3. Extract the packages to /usr/local. instantclient_11_2 directory will be created (adjust as necessary for newer versions).
4. Create symlinks so that the system can see the libraries and headers:
       
        ln -s /usr/local/instantclient_11_2/sdk/include/*.h /usr/local/include/
        ln -s /usr/local/instantclient_11_2/*.dylib /usr/local/lib/
        ln -s /usr/local/instantclient_11_2/*.dylib.11.1 /usr/local/lib/
        ln -s /usr/local/lib/libclntsh.dylib.11.1 /usr/local/lib/libclntsh.dylib
        ln -s /usr/local/instantclient_11_2/libclntsh.dylib.11.1 /usr/local/instantclient_11_2/libclntsh.dylib
        ln -s /usr/local/instantclient_11_2/libclntsh.dylib /usr/local/instantclient_11_2/libclntsh.so
              
5. Fix the Oracle libraries' paths using script from https://gist.githubusercontent.com/kubo/8b3627c57091872a09b6/raw/32c601639afdf45d3ab0dc01249e38d4ac081b61/fix_oralib.sh:

        cd /usr/local/instantclient_11_2
        wget https://gist.githubusercontent.com/kubo/8b3627c57091872a09b6/raw/32c601639afdf45d3ab0dc01249e38d4ac081b61/fix_oralib.sh
        chmod +x fix_oralib.sh
        ./fix_oralib.sh

5. Run MAMPStack's use_mampstack script
6. Enter the following commands to install oci8 support for PHP:

        cd /tmp
        pecl download oci8
        tar -xzf oci8*.tgz
        cd oci8-2.x.y
        phpize
        ./configure --with-oci8=instantclient,/usr/local/instantclient_11_2
        make
        make install
        
    If the above commands fail with a perl error, upgrade to a new MAMPStack version and try again.

    Add the newly created extension to /Applications/mampstack/php/etc/php.d/oci8.ini:
    
        echo extension=oci8.so > /Applications/mampstack/php/etc/php.d/oci8.ini
    
7. Install PDO_OCI (only required with VuFind before commit 173092d27a3410a07ffa90acce26c8cdc87b06db on 10 Aug 2016):

        mkdir /usr/local/instantclient_11_2/include
        mkdir /usr/local/instantclient_11_2/include/oracle
        mkdir /usr/local/instantclient_11_2/include/oracle/11.1
        mkdir /usr/local/instantclient_11_2/include/oracle/11.1/client
        ln -s /usr/local/instantclient_11_2/sdk/include/*.h /usr/local/instantclient_11_2/include/oracle/11.1/client/

        cd /tmp
        pecl download pdo_oci
        tar xvf PDO_OCI-1.0.tgz
        cd PDO_OCI-1.0
        
    We're not done yet. The PDO_OCI package doesn't recognize newer Oracle client versions, so replace config.m4 with [this version](<http://pastebin.com/20T49aHg>) before you continue. It contains changes described in the [VuFind wiki](https://vufind.org/wiki/installing_the_php_oci_driver_for_oracle) to allow configure to recognize newer Oracle client libraries. This will accomplish the task:

        curl http://pastebin.com/raw/20T49aHg > config.m4

    You also need to modify pdo_oci.c and replace any *function_entry* with *zend_function_entry*. This can be done with the following command:

        sed -i -e 's/function_entry pdo_oci_functions/zend_function_entry pdo_oci_functions/' pdo_oci.c

    Then execute these commands:
    
        phpize
        ./configure --with-pdo-oci=instantclient,/usr/local/instantclient_11_2,11.1
        make
        make install
        
    Again add the newly created extension to /Applications/mampstack/php/etc/php.d/pdo_oci.ini:
    
        echo extension=pdo_oci.so > /Applications/mampstack/php/etc/php.d/pdo_oci.ini

8. Modify /Applications/mampstack/apache2/bin/envvars and add the following line as the last line of the file (otherwise the connection will fail due to something or the other not finding the libraries):

        export DYLD_FALLBACK_LIBRARY_PATH="$DYLD_FALLBACK_LIBRARY_PATH:/usr/local/instantclient_11_2/"
        
9. Phew, it's done!