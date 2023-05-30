Asensin Windows Server 22:n asensin Active Directory Domain Servicen. Tein uuden metsän ja domain nimeksi tuli Kiinteisto.intra ja tein koneesta Domain controllerin. Tein uuden admin käyttäjän **peruna**. Tehtiin uusiryhmä **SQLGroup** johon laitettiin tehdystä CSV tiedostosta käyttäjät.

Powershell komento CVS -> AD

```
$csvPath = "C:\Users\peruna\Desktop\Book1.csv"
$users = Import-Csv $csvPath

foreach ($user in $users) {
    $givenName = $user.Givenname
    $surname = $user.Surname
    $name = $user.Name
    $samAccountName = $user."SamAccount name"
    $userPrincipalName = $user."User Principal name"

    $password = "Q2werty" 

    $securePassword = ConvertTo-SecureString -String $password -AsPlainText -Force

    New-ADUser -GivenName $givenName -Surname $surname -Name $name -SamAccountName $samAccountName `
        -UserPrincipalName $userPrincipalName -AccountPassword $securePassword -Enabled $true `
        -ChangePasswordAtLogon $true -PassThru
}
```
Sitten lisättiin käyttäjät ryhmästä **SQLGroup** SQL Serveriin

AD -> MsSQL
```
Import-Module ActiveDirectory
Import-Module SqlServer

$ADGroupName = "SQLGroup"
$serverInstance = "192.168.231.80"
$databaseName = "Kiinteisto"
 $roleNames = @("db_datareader", "db_datawriter", "db_executor")  
# Useampi rooli voi olla $roleNames = @("db_datareader", "db_datawriter")

$group = Get-ADGroup -Identity $ADGroupName
$groupSid = $group.SID.Value

$loginName = "KIINTEISTO\$($group.Name)"
```