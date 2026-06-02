By default we use the brand which is selected in the domain registar config.

If you have different brand, for example per language, or because some clients in your WHMCS install are whitelabeled, you can use the custom hook called `RTRContactBrandResolve`.

And example to split between languages would be:
```
add_hook('RTRContactBrandResolve', 1, function ($vars) {
    $map = ['french' => 'default', 'english' => 'default-us'];
    $clientId = (int) ($vars['clientId'] ?? 0);
    if (!$clientId) return [];
    $lang = \WHMCS\Database\Capsule::table('tblclients')
        ->where('id', $clientId)->value('language');
    return isset($map[$lang]) ? ['brand' => $map[$lang]] : [];
});
```

The first non-empty brand which is returned by any listener (you can set the sequence by using the second parameter of the hook) will be used. If none were found, we fallback to the global registrar-config.

