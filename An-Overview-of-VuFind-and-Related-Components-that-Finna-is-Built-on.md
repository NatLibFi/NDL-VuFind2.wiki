# NDL-VuFind2

This repository is VuFind customized for Finna. Main extensions to vanilla VuFind are the Finna module (module/Finna) and finna2 theme (a heavily customized bootstrap3 based theme).

Finna also uses several other components. See below for more information and pointers.

While it should be possible to install NDL-VuFind2 just like any other VuFind installation, it hasn't actually been tested much. At the very least you will need to enable the custom components in Apache configuration:

`SetEnv VUFIND_LOCAL_MODULES FinnaSearch,FinnaTheme,Finna`

See local/httpd-vufind.conf.sample for an example.

## Solr

Repository: https://github.com/NatLibFi/finna-solr

This replaces VuFind's Solr installation with a separately maintained version. It is customized for Finnish use e.g. with modified tokenization, folding and stemming (using [SolrVoikko](https://github.com/NatLibFi/SolrPlugins)).

## RecordManager

Repository: https://github.com/NatLibFi/RecordManager

RecordManager is used e.g. for harvesting, deduplication and indexing records to Solr.

## Vagrant Environment

Repository: https://github.com/NatLibFi/NDL-VuFind2-Vagrant

For testing and development there is a Vagrant environment. It brings all the components together and allows one to easily install a complete environment. The scripts could also be used for guidance on setting up things.