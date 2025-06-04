> [!IMPORTANT]
> **Deploy to your test environment before performing the upgrade in production!**

> [!IMPORTANT]
> If your system does not run on PHP 8/WHMCS 8 or higher, upgrading to our new module is not possible.

Upgrading from our old registrar module to the new one? Follow the upgrade path below for a smooth transition:

1. Deactivate Realtime Register tools by navigating to System settings → Products & services → Addon modules and clicking deactivate
![image](https://github.com/user-attachments/assets/55ac35ba-e18f-4d37-987e-1616ce21f6fa)
2. Remove the Realtime Register Tools files from your server
3. Remove the old module files from your server (Renaming the filepath to a different path than the required installation filepath is also an option)
4. Install the new registrar module files (for instructions, go to [the Registrar module installation wiki article](https://github.com/realtimeregister/whmcs-domains/wiki/registrar-module-installation)
5. Make sure you use the new additional fields file that's enclosed with the new registrar module files. You'll have to replace the old file with the new one. For more information, go to [the Additionalfields file installation wiki article](https://github.com/realtimeregister/whmcs-domains/wiki/additionalfields-file-installation)
6. Go through all the settings described under the Registrar module configuration section on the [Wiki Navigation page](https://github.com/realtimeregister/whmcs-domains/wiki). The new module has more and different options in the registrar module settings than the old one.
7. That's it, upgrade completed!