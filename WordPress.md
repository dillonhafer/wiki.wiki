## For WordPress to update itself the web server user needs to own the files.

```
sudo chown -R www-data:www-data example.com/
```

## Programmatically update a wordpress site url

```sql
SET @oldsite = 'http://www.oldsite.com';
SET @newsite = 'http://www.newsite.com';
 
UPDATE wp_options SET option_value = replace(option_value, @oldsite, @newsite) WHERE option_name = 'home' OR option_name = 'siteurl';
 
UPDATE wp_posts SET guid = REPLACE (guid, @oldsite, @newsite);
 
UPDATE wp_posts SET post_content = REPLACE (post_content, @oldsite, @newsite);
 
UPDATE wp_postmeta SET meta_value = REPLACE (meta_value, @oldsite, @newsite);
```