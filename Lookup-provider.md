To configure Realtime Register as lookup provider for domain availability checks in WHMCS using the Realtime Register ISproxy or ADAC domain lookup tools, follow the instructions below;


## ADAC

1. Make sure your ADAC API key & TLD set token are set up in the registrar module configuration. For more information go [here](https://github.com/realtimeregister/whmcs-domains/wiki/adac-settings);
2. Go to System settings → Products & Services → Domain Pricing. The selected lookup provider is detailed in the top right of the price list;

![image](https://github.com/user-attachments/assets/c67e972f-7a42-44f9-9db3-f7a716d19738)

3. Make sure Realtime Register is selected as lookup provider. To change the lookup provider settings, click change and select Realtime Register as lookup provider;

![image](https://github.com/user-attachments/assets/157ad88d-2dd2-4725-8021-93c972866715)


4. Configure the TLD's you wish to display as suggestions in addition to your customer's input. Click configure, select the TLD's you wish to display, and click save;

![image](https://github.com/user-attachments/assets/2452ba63-ddc8-458d-ba6f-c77cf94eefcb)

5. ADAC needs to be implemented in your order form template. To select an order form template, go to System settings → System → General settings → Ordering;

![image](https://github.com/user-attachments/assets/add3e105-6fdd-433b-8a8b-ee0a11c74a2f)

6. There are two options to integrate ADAC into an order form template, they're outlined in the table below;

| Setting        | Instructions |
| :--------------: | ------- |
| Realtime Register order form template | Select the Realtime Register order form template, ADAC is integrated in this order form template by default.
| Custom/other order form template | You can implement ADAC into any order form template; add the HTML below to the template file  `domainregister.tpl`. Template include: `{include file="../../../modules/registrars/realtimeregister/resources/views/adac.tpl"}`

7. ADAC will now be used to conduct domain lookups and provide suggestions to your customers search input.

> [!IMPORTANT]
> Please note that in order for search results and domain lookups to be successfully displayed, TLD's need to be active and have prices set in your price list. For instructions on importing prices using the registrar TLD sync functionality included in the Realtime Register WHMCS domains module, go [here](https://github.com/realtimeregister/whmcs-domains/wiki/registrar-tld-sync-&-pricing-import)!

## ISproxy

1. Go to System settings → Products & Services → Domain Pricing. The selected lookup provider is detailed in the top right of the price list;

![image](https://github.com/user-attachments/assets/c67e972f-7a42-44f9-9db3-f7a716d19738)

2. Make sure Realtime Register is selected as lookup provider. To change the lookup provider settings, click change and select Realtime Register as lookup provider;

![image](https://github.com/user-attachments/assets/157ad88d-2dd2-4725-8021-93c972866715)

3. Configure the TLD's you wish to display as suggestions in addition to your customer's input. Click configure, select the TLD's you wish to display, and click save;

![image](https://github.com/user-attachments/assets/2452ba63-ddc8-458d-ba6f-c77cf94eefcb)

4. ISproxy domain lookups will now be used to conduct domain lookups and provide suggestions to your customers search input.

> [!IMPORTANT]
> Please note that in order for search results and domain lookups to be successfully displayed, TLD's need to be active and have prices set in your price list. For instructions on importing prices using the registrar TLD sync functionality included in the Realtime Register WHMCS domains module, go [here](https://github.com/realtimeregister/whmcs-domains/wiki/registrar-tld-sync-&-pricing-import)!

## WHMCS namespinning & WHMCS default WHOIS lookups

For information on configuring WHMCS native loopup providers, go the [WHMCS documentation](https://docs.whmcs.com/domains/lookup-providers/) for instructions.