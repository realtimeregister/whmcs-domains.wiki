To install the Realtime Register WHMCS domains module, follow the instructions below;

> [!IMPORTANT]
> PHP 8 >, WHMCS 8 > & Realtime Register API key required for using the registrar module.

1. Download the ZIP file of the [latest release](https://github.com/realtimeregister/whmcs-domains/releases) (whmcs-domains-rtr-v2.x.y.zip)
2. Run `composer install` (only necessary if you downloaded the source code)
3. Copy `modules/registrars/realtimeregister` to `<whmcs root directory>/modules/registrars/realtimeregister`;
4. Install the additionalfields.php file, [for instructions go here](https://github.com/realtimeregister/whmcs-domains/wiki/additionalfields-file-installation);
5. Go to System settings → Apps & integrations → Domain Registrars;
6. Find the Realtime Register module in the list and click the activate button;

![image](https://github.com/user-attachments/assets/59d16b6f-130f-4a1c-9d2f-cc564ea074da)
![image](https://github.com/user-attachments/assets/01cce7b0-c487-44d2-921c-58fbb66ccb38)

6. Once both the module files & additionalfields.php file have been installed and the module has been activated, you can move on to [creating an API key](https://github.com/realtimeregister/whmcs-domains/wiki/API-configuration) to connect WHMCS to your Realtime Register account. If you already have an API-key you may proceed to [connect WHMCS to your Realtime Register account](https://github.com/realtimeregister/whmcs-domains/wiki/connect-whmcs-to-your-realtime-register-account)