# How To Use

These functions can be used by:

1. Activating the virtualenv

`. venv/bin/activate`


2. Exporting the app

`export FLASK_APP=robots`


Now we can use the functions by using the following syntax

`flask FUNCTION OPTIONS`


# What Does Each Function

## create_project

### Syntax

`flask create_project name url page picture`

**name** is the name of the project. It will be displayed in the website.

**url** is the place where the view of the project exists. For example _home.index_.

**page** is the template of the project.

**picture** is the name of the image that is displayed in the index of the website.


## remove_project

### Syntax

`flask remove_project name`

**name** is the name of the project to be removed.


## change_project_name

### Syntax

`flask change_project_name name new_name`

**name** is the actual name of the project.

**new_name** is the new name of the project.


## change_project_url

### Syntax

`flask change_project_url name new_url`

**name** is the name of the project.

**new_url** is the new url of the project.


## change_project_page

### Syntax

`flask change_project_page name new_page`

**name** is the name of the project.

**new_page** is the new name of the template of the project.


## change_project_picture

### Syntax

`flask change_project_picture name new_picture`

**name** is the name of the project.

**new_picture** is the title of the new image for the project.



# Why
Projects are managed in the console because seldom they are added to the website.

Also projects are pages of the website. They are like the bot controller or streamer pages.