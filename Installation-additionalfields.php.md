Some TLD's require additional information for domain registrants. To this end, we included a modified `additionalfields.php` file, specifically customized for use with Realtime Register. To install the additionalfields.php file, follow the instructions below;

1. To install the additional fields file, Please copy the `additionalfields.php` file to `<whmcs root directory>/resources/domains`
2. The additional domain fields are automatically generated from our TLD-metadata. Installing the additionalfields.php file is enough to implement the additional fields in English.
3. A language file for translation is included for the additional fields in the `lang` directory, the file name is `update_additional_fields_lang.php`.  If an additional field has multiple selectable options, these all can be translated to a lanquage of your choosing. To translate the options, use the format `tld_{tld_name}_{property_name}_{option_key}=translation`.
* Example: `$_LANG['tld_es_entitytype_1'] = '1. Individual';`
4. When new TLD's are added, new language strings need to be added as well. To this end, a script is included:  `cron/update_additional_fields_lang.php`. This script generates a new and up-to-date language file for the additional fields and can be run manually or via a scheduling mechanism.
5. Last but not least, if your keen on customizing the additional fields all together, you can do so following the description that is given for this in the additionalfields.php itself.
* For more information on language variables, go to [https://developers.whmcs.com/languages/overrides/](https://developers.whmcs.com/languages/overrides/)
6. Once you've installed the additional fields file, [continue the module installation from step 4 here.](https://github.com/realtimeregister/whmcs-domains/wiki/Installation-registrar-module)

Please note that there is an option in the registrar module settings to show or hide the additional fields for your customers during the domain order process. For more information, go to the [Registrar module general settings section of this wiki.](https://github.com/realtimeregister/whmcs-domains/wiki/module-general-settings)