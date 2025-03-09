To configure domain auto renewal settings in WHMCS, follow the instructions below;

> [!CAUTION]
> WHMCS auto renewal settings and the autorenew setting in your Realtime Register account are two entirely different settings.

> [!IMPORTANT]
> The WHMCS auto renewal setting automatically automatically generates an invoice for the renewal of a domain before it expires. Upon payment of the invoice, WHMCS sends a renewal command to our API and the invoiced domain is renewed.

> [!IMPORTANT]
> If set to true, the autorenew setting in your Realtime Register account renews domains automatically once a domain reaches the renewal window displayed in the Realtime Register portal.

1. Go to Go to System settings → General settings → Domains and and configure the WHMCS domain auto renewal settings, for instructions on the different options, see the table below;

![image](https://github.com/user-attachments/assets/1020a123-4fe7-4365-967e-71aeabdf2e51)


| Setting        | Instructions |
| :--------------: | ------- |
| Auto renew on payment |  When checked, domains will automatically renew if set to a supported registrar when they are paid for   |
| Auto Renew Requires Product |  When checked, free domains only auto renew when a corresponding active product/service for the same domain is setup |
| Default Auto Renewal Setting | This can be changed per domain, but when checked this option sets the default of whether invoices should auto generate for expiring domains   |

2. Once you've configured the autorenew settings according to your preferences, click 'Save changes';

![image](https://github.com/user-attachments/assets/9a78cc20-1252-4cb4-acff-fd81b50ae6b6)

3. For more instructions on configuring domain autorenewal settings in WHMCS, Go [here](https://docs.whmcs.com/domains/renewals-and-transfers/domain-renewals/);

4. To determine when domains are invoiced to your customers, the domain sync and next due date for domains needs to be configured through  the WHMCS domain sync functionality, for instructions go [here.](https://github.com/realtimeregister/whmcs-domains/wiki/domain-sync-settings)