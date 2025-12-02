To enable DNS management for your customers through the Realtime Register WHMCS registrar module, follow the instructions below;

> [!IMPORTANT]
> Make sure you have the preferred DNS support setting configured correctly in the registrar module configuration before diving into the below instructions. For information on selecting the preferred DNS support settings (Basic or Premium DNS), go [here.](https://github.com/realtimeregister/whmcs-domains/wiki/Registrar-module-registration-profile-&-DNS-support-settings) 

> [!NOTE]
> - Please note that only one service at a time can be used, Premium and Basic DNS services cannot be used simultaneously in our WHMCS module as WHMCS by default only offers support for one type of DNS service.
> - Our module supports one zone per domain.


[Template requirements](#template-requirements)

[Basic DNS settings](#basic-dns-settings)

[Premium DNS settings](#premium-dns-settings)

### Template requirements


For a smooth experience in DNS management through our WHMCS module, it is required to use our template. There are multiple options to do so.

- **Option 1:** Use our included template. Go to System settings → General settings, select the Realtime Register template option, and click save changes:

![image](https://github.com/user-attachments/assets/85bb4320-9df1-4abc-bc66-6923cf90d966)

> [!CAUTION]
> Options 2 & 3 require customizing your own template. This requires extensive knowledge and experience with WHMCS template structure and is only advised if you know what you're doing. For more information about customizing order form templates in WHMCS, go to the WHMCS developer documentation [here](https://docs.whmcs.com/8-13/customization/custom-order-form-templates/).

- **Option 2:** If your (custom) template is based on the `twenty-one` template, switch to our template as base by copying our template from the `realtimeregister/templates/realtimeregister` directory to your WHMCS template directory. Then, in `theme.json` in your parent template, change the line parent as instructed below:

  ```
   parent: twenty-one
  ```
  to
  ```
  parent: realtimeregister
  ```

- **Option 3:** If your custom template does not extend the `twenty-one` template, you can use our template as inspiration to incorporate into your own template. (`clientareadomaindns.tpl` located [here](https://github.com/realtimeregister/whmcs-domains/blob/master/templates/realtimeregister/clientareadomaindns.tpl), `dns/item-row.tpl` located [here](https://github.com/realtimeregister/whmcs-domains/blob/master/templates/realtimeregister/dns/item-row.tpl) and `overview.js` located [here](https://github.com/realtimeregister/whmcs-domains/blob/master/templates/realtimeregister/js/overview.js)).

### Basic DNS settings

> [!IMPORTANT]
> Basic DNS services are free to use and are to be offered to your customers. As we offer this service for free to our resellers, **we oblige our resellers to offer it for free to their customers as well** without exceptions.

> [!NOTE]
> Our module will create at most _one zone_ per domain if used. 

1. Select the Basic DNS service in the registrar module settings. For information on selecting the preferred DNS support settings, go [here](https://github.com/realtimeregister/whmcs-domains/wiki/Registrar-module-registration-profile-&-DNS-support-settings);
2. Go to System settings → Products and services → Domain Pricing and select the TLDs for which you wish to offer DNS management to your customers and save your changes;

![image](https://github.com/user-attachments/assets/a882c8ed-080e-453a-a933-e56c1ce3a21e)
![image](https://github.com/user-attachments/assets/33365795-0da7-4fcc-81e6-34510ed007f3)

3. Since Basic DNS is strictly to be offered for free, no additional configuration is required or allowed **prices may not be set for our Basic DNS services**. Your customers can now use Realtime Register Basic DNS services through the client area. For information on how to manage DNS in the client area, go [here.](https://github.com/realtimeregister/whmcs-domains/wiki/whmcs-client-manage-dns-settings)


### Premium DNS settings

> [!CAUTION]
> Premium DNS services offered by Realtime Register are based on a high-quality and top-of-the-line DNS provider. Pricing may be configured to ensure payment is captured by resellers offering Premium DNS services to their customers using our WHMCS module if they opt to charge their customers for Premium DNS services.

> [!NOTE]
> Our module will create at most _one zone_ per domain if used. 


1. Select the Premium DNS service in the registrar module settings. For information on selecting the preferred DNS support settings, go [here](https://github.com/realtimeregister/whmcs-domains/wiki/Registrar-module-registration-profile-&-DNS-support-settings);
2. Go to System settings → Products and services → Domain Pricing and select the TLDs for which you wish to offer DNS management to your customers and save your changes;

![image](https://github.com/user-attachments/assets/a882c8ed-080e-453a-a933-e56c1ce3a21e)
![image](https://github.com/user-attachments/assets/33365795-0da7-4fcc-81e6-34510ed007f3)


3. Configure pricing for the Premium DNS services. Once you've set prices, save your price changes;

![image](https://github.com/user-attachments/assets/3b8d47ed-3353-4cb5-93ca-2dce85f2a14c)

4. Your customers can now use Realtime Register Premium DNS services through the client area. For information on how to manage DNS in the client area, go [here.](https://github.com/realtimeregister/whmcs-domains/wiki/whmcs-client-manage-dns-settings)