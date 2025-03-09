To configure the domain sync settings in WHMCS, follow the instructions below;

> [!WARNING]
> The WHMCS domain sync ignores domains with autorenew enabled in your Realtime Register account.

> [!TIP]
> For more information on the WHMCS domain sync task, go [here](https://docs.whmcs.com/system/automation/domain-sync-task/)

1. Go to Go to System settings → Automation settings, scroll down to the domain sync settings and configure the WHMCS domain sync settings according to your preferences, for instructions on the different options Go [here](https://docs.whmcs.com/system/automation/automation-settings/#domain-sync-settings);

> [!IMPORTANT]
> It's advised to configure a next due date of 28 days or less before the domain expirydate. Multiple TLD's do not allow for explicit renewals more than 28 days in advance of the expirydate. If a customer pays for a domain renewal invoice more than 28 days in advance of the expirydate for such a TLD, the domain renewal will fail with an error message and is not renewed.

![image](https://github.com/user-attachments/assets/f793b0f9-b029-4569-bdb2-8ece814699d8)

2. Once you've configured the domain sync settings according to your preferences, click 'Save changes';

![image](https://github.com/user-attachments/assets/75e4c33d-aa2f-465b-90be-bff3c2b77634)

3. The domain sync will only sync domains with an auto renew false setting in your Realtime Register account. To turn of auto renewal in your Realtime Register account for all domains managed through WHMCS, run the Realtime Register auto renew dashboard widget from the WHMCS homepage. For instructions, go [here](https://github.com/realtimeregister/whmcs-domains/wiki/module-dashboard-widgets).