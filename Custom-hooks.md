To use custom hooks, you'll have to generate a new file called: 'modules/registrars/realtimeregister/customhooks.php' You can use the template below.

<pre>
&lt;p&gt;&lt;?php
/**
 * Available hooks
 *
 * Renew
 *  realtimeregister_before_RenewDomain
 *  realtimeregister_after_RenewDomain
 * Sync
 *  realtimeregister_before_Sync
 *  realtimeregister_after_Sync
 */

/**
 * @param $params WHMCS params
 * @return mixed
 */
function realtimeregister_before_RenewDomain($params)
{
    return $params;
}

/**
 * Information after the domain renew
 *
 * @param $params
 * @param $renewInfo
 */
function realtimeregister_after_RenewDomain($params, $renewInfo)
{
}

/**
 * @param $params WHMCS params
 * @param $values
 * @param $metadata metadata information of the TLD
 * @param $info Domain info of the domain that is being synced
 * @return mixed
 */
function realtimeregister_before_Sync($params, $values, $metadata, $info)
{
    return $values;
}

/**
 * Last step of the _Sync hook
 *
 * @param $params WHMCS params
 * @param $values
 * @return mixed
 */
function realtimeregister_after_Sync($params, $values)
{
    return $values;
}
&lt;/p&gt;
</pre>

