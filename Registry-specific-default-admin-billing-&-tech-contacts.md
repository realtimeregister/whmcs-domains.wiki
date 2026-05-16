To configure registry specific admin, billing & tech contacts in the Realtime Register registrar module configuration in WHMCS, follow the instructions below;

> [!NOTE]
> Some registries have special requirements on what type of admin, billing & contacts may be used and in some cases, contact properties need to be added to these contacts; otherwise, creates/transfers are not possible. To facilitate uninterrupted domain create and transfer flows in WHMCS, the Realtime Register registrar module includes an option to use pre-defined admin, billing & tech contacts for the registries that have special requirements for the admin, billing & tech contacts.

> [!TIP]
> The below instructions only apply for the .EE, .LV, .NO, .HK, .FI, .CA, & .ES ccTLD's. If you do not plan on offering any of these TLDs's through WHMCS, the below instructions can be skipped. If you plan to offer any of the above TLD's through WHMCS, create and set up the contacts for the relevant TLD's per the instructions below!


1. Go to System settings → Apps & integrations → Domain Registrars → Realtime Register → Configure and click **Contact Handles Overrides**.

![image](https://github.com/user-attachments/assets/8f1f199f-7e37-46fc-b63e-4f796fe0bfb1)
![image](https://github.com/user-attachments/assets/c1b2779c-9ae3-499b-a9d4-d9d9b17d5b28)

> [!IMPORTANT]
> Please note that the contact handle names provided in this form originate from your Realtime Register account, not handle names that originate from WHMCS contacts. To create contacts to provide in this form, follow the instructions in our knowledge base [here.](https://kb.realtimeregister.com/article/246-create-a-new-contact) For an overview of all active contacts in your Realtime Register account that can be provided in this form, login to our portal [here.](https://dm.realtimeregister.com/app/contacts)

2. Provide the contact handle names in the relevant fields. Contact requirements per registry can be found in the table below.

| Setting        | Instructions |
| :--------------: | ------- |
| EERegistry (.EE) admin contact | .EE admin contacts must be a natural person, organizations are not allowed.  |
| NicLV (.LV) admin contact | .LV admin contacts must be a natural person, organizations are not allowed.  |
| Norid (.NO) tech contact | .NO tech contacts must be a natural person, organizations are not allowed.  |
| RegistryHK (.HK) admin contact | .HK admin contacts must be an organization, natural persons are not allowed.  |
| Ficora (.FI) tech contact | .FI tech contacts must be an organization, natural persons are not allowed.   |
| Cira (.CA) admin contact | .CA admin contacts must be a natural person, organizations are not allowed.  |
| Esnic (.ES) admin contact |  .ES admin contacts must be a natural person, organizations are not allowed + **Contact properties** are required. For more information on adding contact properties to a contact, follow the instructions in our knowledge base [here.](https://kb.realtimeregister.com/article/243-contact-properties) |
| Esnic (.ES) billing contact | .ES billing contacts must be a natural person, organizations are not allowed + **Contact properties** are required. For more information on adding contact properties to a contact, follow the instructions in our knowledge base [here.](https://kb.realtimeregister.com/article/243-contact-properties)  |
| Esnic (.ES) tech contact |  .ES tech contacts must be a natural person, organizations are not allowed + **Contact properties** are required. For more information on adding contact properties to a contact, follow the instructions in our knowledge base [here.](https://kb.realtimeregister.com/article/243-contact-properties)  |

> [!CAUTION]
> Please note that the contacts provided in this form override the default contact settings in both the Realtime Register Registrar module settings & WHMCS General settings!

3. Click **Save** to save the registry specific contacts to be used during domain creates/transfers through WHMCS using the Realtime Register Registrar module.
