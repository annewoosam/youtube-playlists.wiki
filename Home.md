Welcome to the youtube-playlists wiki!

A repository for a youtube web-app table for playlists.

playlist_id, channel_name, playlist_name, number_of_videos, last_updated.

Because this is a small table, I will use it to illustrate how we can use repetition across a process to create a more streamlined process for creating a web-page by surfacing patterns. The first pass through was documented in the youtube-creator-monthly wiki.

This time I will cut out the process of creating the table in psql, inserting data into it and querying it because we determined in the first round that creating the model and interactively querying it after the database was seeded in our initial project youtube_monthly_creator would produce the same results.

Once this GitHub repository is created I can start by making my project folder, virtual environment, installing and exporting requirements, creating sub-directories and shell python, html and json files, then connecting the project folder to the GitHub repo then follow this process for all the relate sub-projects.

Then, when I turn to creating the actual code for the files, more patterns appear, allowing me to create template files that can, in a third iteration, be used to further streamline the process by copying and editing templates (using the cp command) rather than create the files and edit them. I can even create a quick table for the 6 files needed to remind me what variables to use each time I need to name a file or create a name for a route, function or variable.

From the Terminal 

```sh
Terminal $ cd vagrant 
Terminal $ vagrant up
Terminal $ vagrant ssh
Vagrant $ cd src
Project Folder $ mkdir YourDirectoryNameBasedOnGitHubRepoNameHere
Project Folder $ virtualenv env
Project Folder $ source env/bin/activate
(env) $ pip install flask
(env) $ pip install flask_sqlalchemy
(env) $ pip install psycopg2
(env) $ pip freeze > requirements.txt
(env) $ mkdir templates
(env) $ mkdir data
(env) $ touch crud.py
(env) $ touch model.py
(env) $ touch seed_database.py
(env) $ touch server.py
(env) $ cd templates
(env) $ touch template.html
(env) $ cd ../data 
(env) $ touch template.json
(env) $ cd ../
(env) $ git init
(env) $ git add crud.py requirements.py server.py model.py seed_database.py, data, templates
(env) $ git commit -a -m "initial commit"
(env) $ git remote add origin https://github.com/YourGithubUserName/YourRepositoryName.git
(env) $ git push origin master
```

Enter your username at the prompt and hit return

Enter your password at the prompt and hit return

Now, if I open up the python, .json and html files from the original youtube-creator-monthly project I will notice some patterns that allow me to create a template for each file.

I need:

> a Model name - generally upper-cased but may be used lower-cased

> a table name - model name, lower-cased and plural

> the column names, sometimes including, sometimes excluding the primary key column

> graph names and the column names I will use for these graphs for the html file

Here's how this plays out:

```sh
Info Needed	model.py	crud.py	seed_database.py	server.py	template.json	template.html
Folder name	N/A	N/A	N/A	N/A	Folder Name to replace template	Folder Name to replace template
Model name	Model name using folder name	Model name lowercased	Model name	Model name both singular and plural lowercased	Model name singular lower case	Model name plural lower cased
Table name	Table name based on pluralizing (adding s to end) the Model name and lowercasing it	N/A	N/A	N/A	N/A	N/A
Column Names	All column names	All column names excepting primary ID	All column names excepting primary ID	All column names excepting primary ID	All column names excepting primary ID	All column names excepting primary ID
Database Name	The database name	N/A	N/A	N/A	N/A	N/A
Chart Names	N/A	N/A	N/A	N/A	N/A	Your Chart name without spaces

```
Once I have a template I can open any file and edit it from the terminal using nano filename and ctrl-X to exit and get the save changes prompt. 

Or, I can drag my folder onto a Visual Studio Code shortcut and use it to do split screen editing of the files side by side, copying the templates. I can even use a linter extension to catch errors and shortcuts to replace all occurrences of an item in the file, but must be careful to start with the longest item name to avoid making mistakes.

When done I'll rename the json and html files to the model name in singular and plural lower-cased, respectively then cd into the folder, commit my changes as "first cycle through" (git commit -a -m "first cycle through") and push the changes out to GitHub (git push origin master).

I'll repeat the process for each sub-project.

Then I'll go into the json file, build the data by copying then populating as many dataset holders as needed, seed the database(python3 seed_database.py), check the data using model.py(python3 -i model.py) interactively.

If satisfied, I'll launch the flask server (python3 server.py) and check that the graph displays properly (using localhost:5000 in a web browser).

In the next iteration, played out on another small database, hours, I will show the refinement for copying the templates rather than creating them.



