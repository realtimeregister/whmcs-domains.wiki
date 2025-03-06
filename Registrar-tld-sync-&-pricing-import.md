To import/sync prices from your Realtime Register account into WHMCS using the registrar TLD sync functionality, follow the instructions below;

1. Go to Utilities → Registrar TLD Sync → Realtime Register;

> [!NOTE]
> Please note that loading all the TLD's can take a while and load speeds are dependent on the performance of the server you're running your WHMCS installation on

![image](https://github.com/user-attachments/assets/0b819816-210a-418f-81ba-6a4af6320d78)
![image](https://github.com/user-attachments/assets/14d94d46-4d29-42dd-9a6a-42c7e60cc4b2)

2. Configure the pricing import/sync parameters according to your preferences, for a detailed explanation of the different options, see the table below; 


| Setting        | Instructions |
| :--------------: | ------- |
| Margin type | Define the margin type you wish to use, there are two options available; the percentage-based margin type and the fixed amount-based margin type.  |
| Profit margin | Based on the margin type selected, you can select the profit margin with this setting. The percentage profit margin allows for a percentage-based profit margin, the fixed amount profit margin allows for a profit margin based on a fixed amount.  |
| Round to next | Select whether to round pricing to a human-friendly number.  |
| Sync redemption/grace fee |  Choose whether or not to sync grace/redemption fees if applicable. |
| Automatic registration | Choose to set TLD for auto registration through Realtime Register. For more information on auto registration, go [here](https://docs.whmcs.com/domains/domain-registrars/#automatic-registration).  |

3. Select the TLD's you wish to import from the available categories;

![image](https://github.com/user-attachments/assets/7ef80e00-2ce0-4da3-84b7-b34458b9917d)

4. If prompted with the below error, set up the relevant exchange rate and reload the pricing sync tool. For more information on configuring currencies & exchange rates in WHMCS go [here](https://docs.whmcs.com/payments/currencies/#exchange-rates);

![image](https://github.com/user-attachments/assets/58bea2ae-6452-4fc0-adbf-5c00ac910d78)

5. Once you've selected all the TLD's you wish to import prices for, click 'Import TLD's'. The importer will import all prices according to your preferences;

![image](https://github.com/user-attachments/assets/de0e5dba-e424-4c40-80cf-6f9897562d65)

Once prices have been set, make sure you set up WHMCS domain auto renewal settings & domain sync settings according to your preferences;

| Setting        | Instructions |
| :--------------: | ------- |
| Domain auto renewal settings | For information on WHMCS domain auto renewal configuration, go [here](https://github.com/realtimeregister/whmcs-domains/wiki/autorenew-settings).  |
| Domain sync settings |  For information on WHMCS domain sync settings and invoice generation, go [here](https://github.com/realtimeregister/whmcs-domains/wiki/domain-sync-settings). |

Additionally, the below products can be configured separately from domain pricing settings;

| Product        | Instructions |
| :--------------: | ------- |
| Premium Domains |  To enable premium domain support in WHMCS using the Realtime Register WHMCS domains module go [here](https://github.com/realtimeregister/whmcs-domains/wiki/premium-domains). |
| ID-protection | To enable ID-protection for the TLD's that support it, go [here](https://github.com/realtimeregister/whmcs-domains/wiki/configure-id-protection).  |