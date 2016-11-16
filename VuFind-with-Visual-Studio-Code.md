# VuFind with Visual Studio Code

## User Settings

This is the user's settings.json example. This is customized for using Visual Studio Code on MacOS with MAMPStack, so fix paths etc. as necessary (executable paths are not needed if the correct versions are in search path already).

    // Place your settings in this file to overwrite the default settings
    {
        "files.trimTrailingWhitespace": true,

        // Controls if opened editors from Quick Open show as preview. Preview editors are reused until they are kept (e.g. via double click or editing).
        "workbench.editor.enablePreviewFromQuickOpen": false,

        // Points to the php-cs-fixer exectuable.
        "phpcsfixer.executablePath": "/Applications/mampstack-7.0.12-0/php/bin/php-cs-fixer",

        "php.executablePath": "/Applications/mampstack-7.0.12-0/php/bin/php"       
    }`

## Workspace Settings

    // Place your settings in this file to overwrite default and user settings.
    {
         // Optional. The name or path of the coding standard to use. Defaults to the one set in phpcs global config.
         "phpcs.standard": "pear",

        // Execute PHP CS Fixer on save
        "phpcsfixer.onsave": true,

        // List of fixers, @see: http://cs.sensiolabs.org/#usage
        "phpcsfixer.fixers":    "no_blank_lines_before_namespaces,function_call_space,trailing_spaces,unused_use,lowercase_keywords,encoding,parenthesis,php_closing_tag,visibility,duplicate_semicolon,extra_empty_lines,no_blank_lines_after_class_opening,no_empty_lines_after_phpdocs,operators_spaces, spaces_before_semicolon,ternary_spaces,concat_with_spaces,short_array_syntax,phpdoc_no_access,remove_leading_slash_use,eof_ending"
    }

## Useful Extensions

* PHP CS Fixer
* PHP Extension Pack
* PHP Intellisense - Crane (at least as long as PHP IntelliSense in the extension package doesn't support autocomplete)
* phpcs
