To configure ADAC domain availability checks in the Realtime Register registrar module configuration in WHMCS, follow the instructions below;

> [!IMPORTANT]
> Please note that if you wish to use the Realtime Register ISPROXY domain lookup, native WHMCS domain lookup, or 3rd party domain lookup as Lookup Provider, the below instructions must be skipped. Instructions to configure the lookup provider settings in WHMCS can be found [here](https://github.com/realtimeregister/whmcs-domains/wiki/lookup-provider)!

> [!IMPORTANT]
> Please note that if you wish to configure ADAC in WHMCS, ADAC needs to be activated in your Realtime Register account. For information on how to configure ADAC for first use, please check our [knowledge base](https://kb.realtimeregister.com/article/200-adac-overview)!

1. Go to System settings → Apps & integrations → Domain Registrars;
2. Find the Realtime Register module in the list and click Configure;
3. Configure ADAC by submitting the TLD set token & ADAC API key;



![image](https://github.com/user-attachments/assets/94860895-e7b2-4630-889d-340c0b1df896)

| Setting        | Instructions |
| :--------------: | ------- |
| TLD set token | Provide the ADAC TLD set token to use for lookups here, the TLD set tokens can be found in our portal [here.](https://adac.realtimeregister.com/tlds/priority_lists/)   |
| API key | Provide the ADAC API key in this field. You can find the ADAC API key in our portal [here.](https://dm.realtimeregister.com/adac/)   |

4. Click save changes to save the ADAC settings in the Realtime Register WHMCS module configuration. To complete configuring ADAC IN WHMCS, make sure Realtime Register is set as lookup provider. Instructions on how to set Realtime Register as lookup provider in WHMCS can be found [here.](https://github.com/realtimeregister/whmcs-domains/wiki/lookup-provider)

![image](https://github.com/user-attachments/assets/e95b8228-9bf8-4f41-ba5a-b4c4092b4d95)