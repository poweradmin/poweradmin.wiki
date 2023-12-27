There are scripts in Poweradmin that enable you to do dynamic DNS updates.

* dynamic_update.php - Script for updating IP address (server side)
* addons/clientip.php - provides your public IP address for dynamic DNS client (server side)
* dynamic_dns_client.sh - Bash script for updating IP address (client side)
* dynamic_dns_client.py - Python script for updating IP address (client side)
* dynamic_dns_client.pl - Perl script for updating IP address (client side)

Create the user template:
1. Go to `User administration`
2. Select `Edit permission template`
3. Then `Add permission template`
4. Give a meaningful name (for example dynamic) and description (For DNS updates)
5. Select permissions (`zone_master_add`, `zone_content_view_own` and `zone_content_edit_own`)

![](https://poweradmin.org/screenshots/dynamic_update1.png)

Create a new user using the previous template:
1. Go to `User administration
2. Select `Add user`
3. Provide user details, user previous template

![](https://poweradmin.org/screenshots/dynamic_update2.png)

Log in as a new user:
1. Select `Add master zone`
2. Provide domain name
3. Go to the created zone
4. Add a record that will be dynamically updated

![](https://poweradmin.org/screenshots/dynamic_update3.png)

![](https://poweradmin.org/screenshots/dynamic_update4.png)

Update dynamic DNS client:

![](https://poweradmin.org/screenshots/dynamic_update5.png)

Then run it:
```
chmod 755 dynamic_dns_client.pl
./dynamic_dns_client.pl
```

Alternatively, you can create a client that sends username and password with basic authentication

![](https://poweradmin.org/screenshots/dynamic_update6.png)


