# Ansible Role: MySQL

Deze role installeert MySQL en maakt een database gebruiker aan.

## Variabelen

- `mysql_user`: gebruikersnaam (standaard: dbuser)
- `mysql_password`: wachtwoord (standaard: dbpassword)

## Hoe je het gebruikt:

```yaml
- hosts: dbservers
  roles:
    - tiffieeee.mysql
```
