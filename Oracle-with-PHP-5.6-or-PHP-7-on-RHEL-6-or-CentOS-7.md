# General

Follow instructions at http://vufind.org/wiki/installing_the_php_oci_driver_for_oracle, but:

* Install the InstantClient from RPMs
* Don't create the symbolic links
* See below for instructions regarding each module

## oci8

* For PHP 5.6: pecl install oci8-2.0.11
* For PHP 7: pecl install oci8

A sample oci8 configure path:
`instantclient,/usr/lib/oracle/12.1/client64/lib`

## PDO_OCI

        ln -s /usr/include/oracle/12.1/client64 /usr/include/oracle/12.1/client
        ln -s /usr/lib/oracle/12.1/client64 /usr/lib/oracle/12.1/client
        cd /tmp
        pecl download pdo_oci
        tar xvf PDO_OCI-1.0.tgz
        cd PDO_OCI-1.0
        curl http://pastebin.com/raw/20T49aHg > config.m4
        sed -i -e 's/function_entry pdo_oci_functions/zend_function_entry pdo_oci_functions/' pdo_oci.c
        phpize
        ./configure --with-pdo-oci=instantclient,/usr,12.1
        make
        make install
