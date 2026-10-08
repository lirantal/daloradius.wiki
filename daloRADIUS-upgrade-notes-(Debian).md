These notes assume a **Debian**-based system and a standard install under `/var/www/daloradius` (via the install script), so treat them as upgrade notes rather than an exhaustive guide: **adapt to your setup!** For the full install procedure, see the section [Install daloRADIUS on Debian](../../wiki/Install-daloRADIUS-on-Debian) of this wiki.

> Run everything as **root**. `raduser`, `radpass`, `raddb` are placeholders.

## 1. Backup (files + DB)

```bash
tar czf /root/daloradius-files-$(date +%F).tar.gz /var/www/daloradius
export MYSQL_PWD='radpass'
mysqldump -u raduser raddb > /root/raddb-$(date +%F).sql
unset MYSQL_PWD
```

## 2. Pull the latest version

```bash
cd /var/www/daloradius
git status
git pull
```

## 3. Execute DB migrations

```bash
cd /var/www/daloradius/contrib/db
export MYSQL_PWD='radpass'
for f in $(ls -1 migrations/*.sql); do
    mariadb -u raduser raddb < "$f"
done
unset MYSQL_PWD
```

## 4. Align conf files

Preserves your current `daloradius.conf.php` values and adds any new keys from the `.sample`.

```bash
cd /var/www/daloradius/app/common/includes
php -r 'require"daloradius.conf.php";$o=$configValues;require"daloradius.conf.php.sample";$m=array_replace($configValues,$o);$out="<?php\n";foreach($m as $k=>$v)$out.="\$configValues[".var_export($k,true)."] = ".var_export($v,true).";\n";file_put_contents("daloradius.conf.php",$out);'
chown www-data:www-data daloradius.conf.php
```

The full backup from step 1 is your safety net if anything looks off.

## 5. Restart Apache

```bash
systemctl restart apache2
```

## 6. Check status

```bash
git status
systemctl status apache2 --no-pager
systemctl status freeradius --no-pager
```

## 7. Test & finalize

1. Open daloRADIUS in your browser and log in.
2. Go to **Config → General → Users Settings** and hit **Apply** to finalize `daloradius.conf.php`.
3. Confirm the app behaves as expected.

## 8. Archive backups

Once everything is verified working:

```bash
mkdir -p /root/daloradius-backups
mv /root/daloradius-files-*.tar.gz /root/raddb-*.sql /root/daloradius-backups/
```

That's basically it. Adapt paths if you changed the install location, and restart whatever reverse proxy you use if it isn't Apache.

---

## PDO migration prerequisites

When upgrading from a version using PEAR DB to a version using PDO, check the following prerequisites before updating the application.

### PDO MySQL driver

The `pdo_mysql` extension must be enabled in the PHP runtime serving daloRADIUS.

Standard Debian installations using the `php-mysql` package normally already include both `mysqli` and `pdo_mysql`, so **no additional package installation is usually required**.

Check the PHP CLI driver with:

    php -r 'exit(class_exists("PDO") && in_array("mysql", PDO::getAvailableDrivers(), true) ? 0 : 1);'
    echo $?

An exit status of `0` confirms that the driver is available in PHP CLI. Also verify the PHP runtime used by Apache or PHP-FPM if it uses a different PHP version or configuration.

If the driver is missing, install or enable the MySQL extension for the PHP version serving daloRADIUS, then restart the relevant PHP service.

### InnoDB tables — especially for older installations

The migrated transactional operations require **InnoDB** tables to ensure that failed operations can be rolled back safely.

Older installations may still contain **MyISAM** tables. Updating the application files does not automatically convert these tables, and some write operations may be refused if the participating tables are not transactional.

Select the daloRADIUS database and run this read-only query:

    SELECT TABLE_NAME, ENGINE
    FROM information_schema.TABLES
    WHERE TABLE_SCHEMA = DATABASE()
      AND TABLE_TYPE = 'BASE TABLE'
      AND ENGINE <> 'InnoDB';

If no rows are returned, all base tables in the selected database use InnoDB.

If tables are returned, review them before upgrading. Any required conversion should be planned separately, with a verified database backup and consideration of local schema customizations. **Do not blindly convert all tables on a production installation.**

### Existing SQL configuration

**No database configuration change is required solely because of the switch from PEAR DB to PDO.**

The existing `mysql` and `mysqli` database-type values remain supported and both select the PDO MySQL driver.

Keep the existing database host, port, name, username and password in `app/common/includes/daloradius.conf.php`. There is no need to replace the database-type value with `pdo` or `pdo_mysql`.


---

*Credits: these notes were created by **Filippo Lauria**, based on the [post](../issues/703#issuecomment-4799205968) by @CookieSource.*
