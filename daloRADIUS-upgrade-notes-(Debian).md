# daloRADIUS upgrade notes (Debian)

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

*Credits: these notes were created by **Filippo Lauria**, based on the [post](../issues/703#issuecomment-4799205968) by @CookieSource.*
