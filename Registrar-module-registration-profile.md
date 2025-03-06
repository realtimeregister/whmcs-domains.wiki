To configure the registration profile settings in the Realtime Register registrar module configuration in WHMCS, follow the instructions below;

> [!CAUTION]
> Please note that changing default contacts in the registrar module configuration overrides the default contact settings in the General settings > Domains in WHMCS!

1. Go to System settings → Apps & integrations → Domain Registrars;
2. Find the Realtime Register module in the list and click Configure;
3. Configure the default admin, billing & tech contacts;

![image](https://github.com/user-attachments/assets/a3071151-2b01-49ab-8d45-134f944d08aa)

| Setting        | Instructions |
| :--------------: | ------- |
| Registration profile admin handle  | Provide the default admin contact to be used for domains registered/transferred through the Realtime Register registrar module here. For an overview of  all active contacts in your Realtime Register account that can be set as default admin contact, login to our portal [here.](https://dm.realtimeregister.com/app/contacts)   |
| Registration profile billing handle |  Provide the default billing contact to be used for domains registered/transferred through the Realtime Register registrar module here. For an overview of  all active contacts in your Realtime Register account that can be set as default billing contact, login to our portal [here.](https://dm.realtimeregister.com/app/contacts)   |
|Registration profile tech handle| Provide the default tech contact to be used for domains registered/transferred through the Realtime Register registrar module here. For an overview of  all active contacts in your Realtime Register account that can be set as default tech contact, login to our portal [here.](https://dm.realtimeregister.com/app/contacts)   |
|Registry specific default Admin, Billing and Tech contacts|Multiple registries have special requirements for admin, billing & tech contacts. To facilitate these requirements, you can set unique admin, billing & tech contacts for the registries that have special requirements for these contacts. For more information on which registries have special requirements and how to setup these contacts, go to the default admin/billing/tech contacts wiki page [here](https://github.com/realtimeregister/whmcs-domains/wiki/registry-specific-default-admin-billing-&-tech-contacts)|

4. Once you've setup everything you need in the registration profile section, you can continue with the ADAC settings [here.](https://github.com/realtimeregister/whmcs-domains/wiki/adac-settings) If no additional module configuration is necessary, click 'save changes'.

![image](https://github.com/user-attachments/assets/c11ee0d4-63e3-48fe-86d4-17bfef01456a)
