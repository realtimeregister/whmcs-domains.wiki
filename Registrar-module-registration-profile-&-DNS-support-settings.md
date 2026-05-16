To configure the **Registration profile & DNS support settings** in the Realtime Register registrar module configuration in WHMCS, follow the instructions below;


> [!CAUTION]
> Please note that changing default contacts in the registrar module configuration overrides the default contact settings in the General settings → Domains in WHMCS!

1. Go to System settings → Apps & integrations → Domain Registrars → Realtime Register → Configure.

<img alt="image" src="https://github.com/user-attachments/assets/50e6dbde-9908-47b7-a9cd-c98764b1c8f0" />

2. Configure the **Registration profile and DNS settings** according to your preferences.

| Setting        | Instructions |
| :--------------: | ------- |
| Registration profile admin handle  | Provide the default admin contact to be used for domains registered/transferred through the Realtime Register registrar module here. For an overview of  all active contacts in your Realtime Register account that can be set as default admin contact, login to our portal [here.](https://dm.realtimeregister.com/app/contacts)   |
| Registration profile billing handle |  Provide the default billing contact to be used for domains registered/transferred through the Realtime Register registrar module here. For an overview of  all active contacts in your Realtime Register account that can be set as default billing contact, login to our portal [here.](https://dm.realtimeregister.com/app/contacts)   |
|Registration profile tech handle| Provide the default tech contact to be used for domains registered/transferred through the Realtime Register registrar module here. For an overview of  all active contacts in your Realtime Register account that can be set as default tech contact, login to our portal [here.](https://dm.realtimeregister.com/app/contacts)   |
|Registry specific default Admin, Billing and Tech contacts|Multiple registries have special requirements for admin, billing & tech contacts. To facilitate these requirements, you can set unique admin, billing & tech contacts for the registries that have special requirements for these contacts. For more information on which registries have special requirements and how to setup these contacts, go to the default admin/billing/tech contacts wiki page [here](https://github.com/realtimeregister/whmcs-domains/wiki/registry-specific-default-admin-billing-&-tech-contacts)|
|DNS Support|Enables the support of DNS management in WHMCS through your Realtime Register account. Select **none** to disable DNS management. Select **BASIC** to enable DNS management through our Basic DNS services. Select **PREMIUM** for DNS management through our Premium DNS services. For more information on Basic vs. Premium DNS, check our website [here.](https://realtimeregister.com/what-we-offer/add-products/premiumdns/) For more in-depth information on configuring DNS management in our WHMCS module, go [here](https://github.com/realtimeregister/whmcs-domains/wiki/DNS-Management)|
|DNS Vanity Nameserver 1|Field to provide vanity nameserver host 1 when using Realtime Register Premium DNS services through WHMCS. For more information on Vanity nameserver setups through Realtime Register Premium DNS services, go [here.](https://kb.realtimeregister.com/article/372-setup-vanity-nameservers-for-premium-dns-zones)|
|DNS Vanity Nameserver 2|Field to provide vanity nameserver host 2 when using Realtime Register Premium DNS services through WHMCS. For more information on Vanity nameserver setups through Realtime Register Premium DNS services, go [here.](https://kb.realtimeregister.com/article/372-setup-vanity-nameservers-for-premium-dns-zones)


3. Once you've setup everything you need in the registration profile & DNS support settings, you can continue with the ADAC settings [here.](https://github.com/realtimeregister/whmcs-domains/wiki/adac-settings) If no additional module configuration is necessary, click **Save changes**.
