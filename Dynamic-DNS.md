There are scripts in Poweradmin that enable you to do dynamic DNS updates.

* dynamic_update.php - Script for updating IP address (server side)
* addons/clientip.php - provides your public IP address for dynamic DNS client (server side)
* addons/dynamic_dns_client.sh - Bash script for updating IP address (client side)
* addons/dynamic_dns_client.py - Python script for updating IP address (client side)
* addons/dynamic_dns_client.pl - Perl script for updating IP address (client side)

Create the user template:
1. Choose `Add permission template` from the top `Users` menu 
2. Give a meaningful name (for example dynamic) and description (For DNS updates)
3. Select permissions (`zone_master_add`, `zone_content_view_own` and `zone_content_edit_own` or `zone_content_edit_own_as_client` or `zone_content_edit_others`)

![](https://docs.poweradmin.org/screenshots/dynamic_update_01.png)

Create a new user using the previous template:
1. Choose `Add user` from the top `Users` menu
2. Provide user details, user previous template

![](https://docs.poweradmin.org/screenshots/dynamic_update_02.png)

Log in as a new user:
1. Select `Add master zone`
2. Provide domain name
3. Go to the zone you created
4. Add a record that will be updated dynamically

![](https://docs.poweradmin.org/screenshots/dynamic_update_03.png)

![](https://docs.poweradmin.org/screenshots/dynamic_update_04.png)

Update dynamic DNS client. Depending on your preference, you can use Shell, Perl, or Python script

![](https://docs.poweradmin.org/screenshots/dynamic_update05.png)

Then run it:
```
chmod 755 dynamic_dns_client.sh
./dynamic_dns_client.sh
```

Alternatively, you can create a client that sends username and password with basic authentication

![](https://docs.poweradmin.org/screenshots/dynamic_update06.png)


