Welcome to the walgprog wiki!

# Run locally
To run WALGPROG in your machine is advisable for you follow these instructions:

**Obs.:** Commands started with $ are runned in terminal with no super user (sudo).

#### 1. Prerequisites
Firstly you need install these packages:

* nodejs
* libpq-dev
* postgresql
* postgresql-contrib
* imagemagick

Then, you need install the Bundler and Rails gems using this commands:

    $ gem install bundler
    $ gem install rails

#### 2. Create a folder to project and enter it:
Normally this folder is created in Documents, you could use follow commands:

    $ mkdir Documents/project
    $ cd Documents/project

#### 3. Clone the project
To clone the project repository, just use this command:

    $ git clone https://github.com/TSIDW5/walgprog.git

#### 4. Enter in folder of repository

    $ cd walgprog

#### 5. Install dependencies
At first, its necessary install all gems of Ruby. So, use this command:

    $ bundle install

#### 6. Setup postgres
Use this command to copy the settings file for connection to the database:

    $ cp config/application.yml.example config/application.yml

After copy the settings file, is necessary change username, password and host in this file.

    db.username: postgres
    db.password: postgres
    db.host: localhost

#### 7. Setup mailer
In the same file of **Setup postgres** you need setup data to mailer. In this project we use the mailtrap.io to send emails.

    mailer.smtp.username: 'username'
    mailer.smtp.password: 'password'

#### 8. Create the database and the tables

    $ rails db:create
    $ rails db:migrate
    $ rails db:seed

#### 9. Run the application

    $ rails s

#### 10. Access the application in your browser

* The public page url is http://localhost:3000
* The public page url is http://localhost:3000/admins

# To contribute
We hope you are interested in contributing to WALGPROG project. We wait for you!

#### 1. Fork
Firstly you need go to https://github.com/TSIDW5/walgprog and fork it.

#### 2. Getting your fork
You just need access your git profile and find the WALGPROG repository.

#### 3. Cloning your fork
Considering you are in the folder of your preference. To start developing, clone your fork using this command:

    $ git clone https://github.com/yourUser/walgprog.git

#### 4. Enter in your fork

    $ cd walgprog

#### 5. Adding reference to main WALGPROG repository

    $ git remote add upstream https://github.com/TSIDW5/walgprog.git

After you run the command above, you could see all repositories in your git instance with this command:

    $ git remote -v

So, probably you will see remotes like this:

    origin	git@github.com:yourUser/walgprog.git (fetch)
    origin	git@github.com:yourUser/walgprog.git (push)
    upstream	git@github.com:TSIDW5/walgprog.git (fetch)
    upstream	git@github.com:TSIDW5/walgprog.git (push)

Where:

1. The **origin** is your fork. So, you have read and write access on this remote.
2. The **upstream** is the reference to main WALGPROG repository. So, you only have read access on this remote.

