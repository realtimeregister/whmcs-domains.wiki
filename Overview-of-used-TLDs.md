To keep overview of the TLDs you use from Realtime Register, we've created a cronjob that'll show you these TLDs in the 
`Registrar TLD` overview.

The cronjob should be run from the realtimeregister directory as followed:
```shell
php src/Cron/generate_active_categories.php > ../../../resources/domains/categories.json
```

Afterward, you’ll see the TLDs you use in the overview as indicated below:

<img width="543" height="280" alt="active-tld-categories" src="https://github.com/user-attachments/assets/16825509-5ea7-4a55-8b8d-30a991be61f9" />

You can add it as a cronjob in your vm. We suggest running this cronjob every 24 hours.