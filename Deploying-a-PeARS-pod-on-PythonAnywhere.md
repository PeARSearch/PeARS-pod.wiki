So you want to have a PeARS pod. Your pod is going to have to be somewhere on the Web where people can find it. This page is a step-by-step guide to deploying your pod on a friendly, free service called [PythonAnywhere](https://www.pythonanywhere.com).

## Step 1: get a PythonAnywhere account

First, head over to [https://www.pythonanywhere.com](https://www.pythonanywhere.com) and create a free account. Be mindful when you create your username, because PythonAnywhere URLs are of the type *your-username.pythonanywhere.com*, so your pod's URL will depend on the choice you make now. It is worth choosing an informative username, so that if your pod is, for instance, about Salsa dancing, you may want to choose *salsadancing* as username.  (If you want to make your pod fancier at some point, you can always switch later to a paid account which gives you the possibility to use your own domain name, but PeARS does not depend on that).

## Step 2: clone the PeARS-pod repository

Once you're logged into your PythonAnywhere account, open a bash console from your dashboard, by clicking on 'bash' under the 'Consoles' column. This will bring up a console you can type in.

In the console, execute the following three commands, making sure to type 'Enter' at the end each one:

    git clone https://github.com/PeARSearch/PeARS-pod.git
    cd PeARS-Pod/app/static/spaces/
    unzip english.dm.zip

So now, the PeARS pod code is safely stored on your account.

## Step 3: Create a Web app

Go back to the main PythonAnywhere dashboard by clicking on the python icon at the top left-hand side. Click on 'Open Web tab' under 'Web apps'. Click on 'add a new  web app' and follow the instructions, making the following choices:

* Click 'next' on the first dialogue about the name of your app.
* Click 'manual configuration' on 'select a python web framework'.
* Choose 'python 3.5' (this is the tested version for PeARS Pod).
* Click 'next' on 'manual configuation'.

Once you are on the configuration page, click on the link for your 'WSGI configuration file'. Delete everything in the file and copy paste the following, making sure to replace *your-username* with your actual username (for instance, *salsadancing*):
    
    # This file contains the WSGI configuration required to serve up your
    # web application at http://<your-username>.pythonanywhere.com/
    # It works by setting the variable 'application' to a WSGI handler of some
    # description.

    import sys

    # add your project directory to the sys.path
    project_home = u'/home/your-username/PeARS-pod'
    if project_home not in sys.path:
        sys.path = [project_home] + sys.path

    # import flask app but need to call it "application" for WSGI to work
    from app import app as application
    
Click on 'save' at the top right corner of the screen. Once saving has taken place, click on the 'reload' button (the two little circular arrows).

Congratulations! You can now visit your new-born pod at *your-username.pythonanywhere.com*.

## Step 4: Customising the pod's name and description

Now we need to customise things a bit. Go and explore your files by going to your PythonAnywhere dashboard and clicking on 'files'. Navigate to the *PeARS-pod* directory and click on the *me.txt* file. This is the file containing some basic description about what your pod is about. Edit this file as you see fit, save, and reload your pod. For the sake of this example, we are going to use the following configuration:

    name = Test Pod
    description = A test PeARS pod, to see if things work.
    language = English

You can see the changes you've just made by reloading the page at *your-username.pythonanwhere.com*.

## Step 5: Creating the database

Now, we need to feed the pod. As you can see on your front page, it currently has 0 pages indexed...

First, we're going to need to create a database to store all the relevant information. Click on the PythonAnywhere 'databases' link at the top right-hand corner of the dashboard, and follow the instructions to 'initialize MySQL'. Once the database is created, you will find yourself on a 'MySQL setting' page, where you can create a new database. Under 'Database name', type 'spaces' and click the 'create' button.

Now, head back to your files, using the 'files' link at the top of the page again. Navigate to the *app/\_\_init\_\_.py* file, and under the line that reads 'configurations', add the following:

    SQLALCHEMY_DATABASE_URI = "mysql+mysqlconnector://{username}:{password}@{hostname}/{databasename}".format(
            username="your-username",
            password="your-password",
            hostname="your-username.mysql.pythonanywhere-services.com",
            databasename="your-username$spaces",
            )
    app.config["SQLALCHEMY_DATABASE_URI"] = SQLALCHEMY_DATABASE_URI
    app.config["SQLALCHEMY_POOL_RECYCLE"] = 299
    app.config["SQLALCHEMY_TRACK_MODIFICATIONS"] = False

Change each instance of 'your-username' to your actual username, and 'your-password' to the MySQL password you have just chosen. Save and reload. Your app is now linked to your database

## Step 6: indexing some pages
