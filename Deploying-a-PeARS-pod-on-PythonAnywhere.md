# Deploying a PeARS pod on PythonAnywhere

So you want to have a PeARS pod. Your pod is going to have to be somewhere on the Web where people can find it. This page is a step-by-step guide to deploying your pod on a friendly, free service called [PythonAnywhere](https://www.pythonanywhere.com).

## Step 1: get a PythonAnywhere account

First, head over to [https://www.pythonanywhere.com](https://www.pythonanywhere.com) and create a free account. Be mindful when you create your username, because PythonAnywhere URLs are of the type *your-username.pythonanywhere.com*, so your pod's URL will depend on the choice you make now. It is worth choosing an informative username, so that if your pod is, for instance, about Salsa dancing, you may want to choose *salsadancing* as username.  (If you want to make your pod fancier at some point, you can always switch later to a paid account which gives you the possibility to use your own domain name, but PeARS does not depend on that).

## Step 2: clone the PeARS-pod repository

Once you're logged into your PythonAnywhere account, open a bash console from your dashboard, by clicking on 'bash' under the 'Consoles' column. This will bring up a console you can type in.

In the console, execute the following three commands, making sure to type 'Enter' at the end each one:

    `git clone https://github.com/PeARSearch/PeARS-pod.git`
    `cd PeARS-Pod/app/static/spaces/`
    `unzip english.dm.zip`

So now, the PeARS pod code is safely stored on your account.

## Step 3: Create a Web app

Go back to the main PythonAnywhere dashboard by clicking on the python icon at the top left-hand side. Click on 'Open Web tab' under 'Web apps'. Click on 'add a new  web app' and follow the instructions, making the following choices:

* Click 'next' on the first dialogue about the name of your app.
* Click 'manual configuration' on 'select a python web framework'.
* Choose 'python 3.5' (this is the tested version for PeARS Pod).
* Click 'next' on 'manual configuation'.

Once you are on the configuration page, click on the link for your 'WSGI configuration file'. Delete everything in the file and copy paste the following, making sure to replace *your-username* with your actual username (for instance, *salsadancing*:
    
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
    