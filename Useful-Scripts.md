# Azure SQL - Create Managed Identity users

## Create login on master database
``` 
CREATE LOGIN [user or security group name from Azure AD] FROM EXTERNAL PROVIDER
```

## Create Users on individual database(s)
```
CREATE USER [user or security group name from Azure AD] FOR LOGIN [user or security group name from Azure AD]
ALTER ROLE [db_datareader] ADD MEMBER [user or security group name from Azure AD]
ALTER ROLE [db_datawriter] ADD MEMBER [user or security group name from Azure AD]
```