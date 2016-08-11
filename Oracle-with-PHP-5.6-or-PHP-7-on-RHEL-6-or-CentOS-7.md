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

## PDO_OCI (only required with VuFind before commit 173092d27a3410a07ffa90acce26c8cdc87b06db on 10 Aug 2016)

(Adapted from https://github.com/CakeDC/cakephp-oracle-driver/blob/master/docs/Php7PdoOciExtensionSetup.md)

* Download the PHP sources, matching the current PHP version installed `php -v`

```
cd /root
mkdir src
cd src
wget http://be.php.net/distributions/php-7.y.z.tar.gz
tar xfvz php-7.y.z.tar.gz
```

* Compile and install the extension

```
cd php-7.y.z
cd ext
cd pdo_oci
phpize
./configure --with-pdo-oci=instantclient,/usr,12.1
make
make install
echo extension=pdo_oci.so > /etc/php.d/pdo_oci.ini
php -i |grep oci
```
