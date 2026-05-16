To configure the general settings in the Realtime Register registrar module configuration in WHMCS, follow the instructions below;

1. Go to System settings → Apps & integrations → Domain Registrars → Realtime Register → Configure.

<img alt="image" src="https://github.com/user-attachments/assets/1a419b78-8cb2-4250-b34e-6c41e3cfeb5b" />

2. Configure the **General settings** according to your needs/preferences.

| Setting        | Instructions |
| :--------------: | ------- |
| Brand  | Provide the brand handle name of the brand you wish to use for all domains managed through the Realtime Register registrar module, by default your default brand handle is prefilled here. For an overview of the active brands in your Realtime Register account, login to our portal [here](https://dm.realtimeregister.com/app/branding)   |
| Contact handle prefix | Here, you can configure a prefix the registrar module uses when creating new domain contacts in your Realtime Register account, by default the srs_ prefix is used.|
|Transfer lock| When enabled, a transfer lock is set by default for all new domains added to WHMCS through the Realtime Register registrar module.|
|Keep nameservers for transfers|When enabled, during transfers nameservers are kept as is for all domain transfers requested in WHMCS through the Realtime Register registrar module.|
|Required additional fields|When enabled additional fields provided through the additionalfields.php file are shown to customers during domain creates/transfers. When disabled, all the TLD's that require additional fields have to be provided admin side after an order has been placed by a client/customer.|
|DNSSec|When enabled, DNSSEC support is activated for extensions that support DNSSEC. For more information about DNSSEC support per TLD, check our [TLD-metadata.](https://dm.realtimeregister.com/app/support/metadata#tab-dnssec)|
|Test mode|When enabled, WHMCS connects to our OTE environment instead of production.|
|Debug errors|When enabled, module error logging will be logged in the module log section of WHMCS.|
|Debug API requests|Here you can submit an email address on which you wish to receive debug information through email.|

3. Once you've setup everything you need in the **General settings** section, you can continue with the registration profile settings [here.](https://github.com/realtimeregister/whmcs-domains/wiki/Registrar-module-registration-profile-&-DNS-support-settings) If no additional module configuration is necessary, click **Save changes**.

