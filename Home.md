powershell try

```ps1
$a = Invoke-RestMethod -Uri http://ezb_sta.fqdn:5000/token -UseDefaultCredentials
if($a) {
  $h = @{}
  $h.Authorization = "bearer "+ $a.access_token
  $h."EZB-VAULT-KEY" = "AEScryptKEY"
  $key = @{}
  $key.key = "firstkey"
  $key.value = "firstvalue"
  Invoke-RestMethod -Headers $h -Uri https://ezb_vault.fqdn:5200/ -Method Post -Body $( $key | ConvertTo-Json -Compress) -UserAgent "application/json"
}
# get one key: Invoke-RestMethod -Headers $h -Uri https://chavers-desk:5200/firstkey
# get all key: Invoke-RestMethod -Headers $h -Uri https://chavers-desk:5200
# update  key: Invoke-RestMethod -Headers $h -Uri https://chavers-desk:5200/firstkey -Method Put -Body $( $key | ConvertTo-Json -Compress) -UserAgent "application/json"
# delete  key: Invoke-RestMethod -Headers $h -Uri https://chavers-desk:5200/firstkey -Method Delete
```