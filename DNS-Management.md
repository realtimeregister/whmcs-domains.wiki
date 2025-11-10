To use our new DNS management functionality in WHMCS, you will need to go through a couple of simple steps:

First of all, you need to use our template, in order to make the experience for your users as smooth as possible, there are a few of
ways to do this:
* If your own template is based on `twenty-one`, switch to our template as a base, for this, copy our template from `realtimeregister/templates/realtimeregister` to your WHMCS template directory and change your parent template in your `theme.json` the lines:
  ```
   parent: twenty-one
  ```
  to
  ```
  parent: realtimeregister
  ```
* If you use a basic `twenty-one`, please switch to our template:
<img width="951" height="229" alt="image" src="https://github.com/user-attachments/assets/775db737-4bf7-4269-8d84-266e864adfe0" />

* If your template doesn't extend `twenty-one`, you can use our template as inspiration (`clientareadomaindns.tpl`, `dns/item-row.tpl` and `overview.js`)

Second step is deciding which functionalities you wish to offer to your clients, there are two options:

Go to System settings → Apps & integrations → Domain Registrars

Here you can set the type of support,
<img width="1271" height="185" alt="499843348-083f886b-bc07-4101-99d3-55fda4c43473" src="https://github.com/user-attachments/assets/ca6c6811-5149-4567-b460-7c286f4a7c16" />
1) None (this is the default, this disables the DNS mangement)
2) [Premium DNS](https://realtimeregister.com/what-we-offer/add-products/premiumdns/). 
3) Basic DNS

If you choose for option 2, you can set the price for the dns support at:
Go to System settings → Apps & integrations → Domain pricing
<img width="1062" height="259" alt="Screenshot 2025-11-10 at 15 09 07" src="https://github.com/user-attachments/assets/0217564e-5fdc-4f71-b527-8073374ad790" />

You can set per TLD if you wish to enable DNS management. At the right, underneath Domain Addons you can set the price for this option.
<img width="346" height="163" alt="Screenshot 2025-11-10 at 15 11 28" src="https://github.com/user-attachments/assets/c9a96995-a701-4fe1-8df5-700c485b4aab" />


> [!NOTE]
> Our module will create at most _one zone_ per domain if used. 