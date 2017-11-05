# How To Use 
These functions can be used by:
1. Activating the virtualenv

`. /venv/bin/activate`

2. Exporting the app

`export FLASK_APP=robots`

Now we can use the functions by using the following syntax

`flask FUNCTION OPTIONS`


# What Does Each Function

## create_user
### Syntax

`flask create_user username password`

**username** is obviously the username of the new user.

**password** is the password of the new user.


## remove_user
### Syntax

`flask remove_user username`

**username** is the name of the user that is going to be removed.


## change_user_password
### Syntax

`flask change_user_password username password`

**username** is the name of the user whose password is going to be changed.

**password** is the new password of the user


## change_username
### Syntax

`flask change_username username new_username`

**username** is the original username of the user.

**new_username** is the new username of the user.


# Why
Users are managed in the console because probably there will be only one. This website is designed to be of persona use.