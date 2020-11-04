# How to Run Our Service

1. Dev Follow the steps mentioned here [Click me](https://github.com/vivek-at-work/rent-a-car#dev-setup)

2. Production: You may want to run it behind a reverse proxy like Nginx.   


## Runing our DB migrations

`python manage.py migrate`  
`Operations to perform:  `
  `Apply all migrations: admin, auth, authtoken, bookings, catalogue, contenttypes, customers, sessions    `
`Running migrations:`  `
  `Applying customers.0001_initial... OK    `
  `Applying contenttypes.0001_initial... OK    `
  `Applying admin.0001_initial... OK    `
  `Applying admin.0002_logentry_remove_auto_add... OK  `
  `Applying admin.0003_logentry_add_action_flag_choices... OK  `
  `Applying contenttypes.0002_remove_content_type_name... OK  `
  `Applying auth.0001_initial... OK  `
  `Applying auth.0002_alter_permission_name_max_length... OK  `
  `Applying auth.0003_alter_user_email_max_length... OK  `
  `Applying auth.0004_alter_user_username_opts... OK  `
  `Applying auth.0005_alter_user_last_login_null... OK  `
  `Applying auth.0006_require_contenttypes_0002... OK  `
  `Applying auth.0007_alter_validators_add_error_messages... OK  `
  `Applying auth.0008_alter_user_username_max_length... OK  `
  `Applying auth.0009_alter_user_last_name_max_length... OK  `
  `Applying auth.0010_alter_group_name_max_length... OK  `
  `Applying auth.0011_update_proxy_permissions... OK  `
  `Applying auth.0012_alter_user_first_name_max_length... OK  `
  `Applying authtoken.0001_initial... OK  `
  `Applying authtoken.0002_auto_20160226_1747... OK  `
  `Applying authtoken.0003_tokenproxy... OK  `
  `Applying catalogue.0001_initial... OK  `
  `Applying bookings.0001_initial... OK  `
  `Applying catalogue.0002_auto_20201030_0541... OK  `
  `Applying sessions.0001_initial... OK  `   
`


## Adding an admin user:
`python manage.py createsuperuser  `
`Contact number: 9657946755  `
`Name: Vivek Srivastava  `
`Date of birth: 14-07-1989  `
`Error: “14-07-1989” value has an invalid date format. It must be in YYYY-MM-DD format.  `
`Date of birth: 1989-07-14   `
`Password:   `
`Password (again):     `
`Superuser created successfully.    `