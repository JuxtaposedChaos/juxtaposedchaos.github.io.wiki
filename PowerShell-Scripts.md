## Scripts used regularly:

### Azure AD Delta sync:
```powershell
# Update the aadc server variable with your server name or update script to reflect your Azure Active Directory Connect server's name.
$aadcServer = SERVERNAME 
Invoke-Command -ComputerName $aadcServer -ScriptBlock {Start-ADSyncSyncCycle -PolicyType Delta}
```


---
### Windows Domain Controller(s) Sync:

```powershell
# Locates domain controllers and forces a sync on all active Domain Controllers, after prints out Server name and it's replication status.
(Get-ADDomainController -Filter *).Name | Foreach-Object { repadmin /syncall $_ (Get-ADDomain).DistinguishedName /AdeP | Out-Null}
Get-ADReplicationPartnerMetadata -Target "$env:userdnsdomain" -Scope Domain | Select-Object Server, LastReplicationSuccess
```