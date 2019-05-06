Welcome to the walgprog wiki!

# Run locally
To run WALGPROG locally follow these instructions:

**Obs.:** Commands started with $ are runned on terminal without super user (sudo).

#### 1. Requirements
Firstly install these packages::

* nodejs
* libpq-dev
* postgresql
* postgresql-contrib
* imagemagick

Now isntall bundler and rails gems using the commands below:

    $ gem install bundler
    $ gem install rails

#### 2. Create a new folder and access it:
Use the commands below to create and access the new folder:

    $ mkdir Documents/project
    $ cd Documents/project

#### 3. Clone the project
Clone the walgprog project:

    $ git clone https://github.com/TSIDW5/walgprog.git

#### 4. Access the project folder:

    $ cd walgprog

#### 5. Install dependencies
Install ruby gems:

    $ bundle install

#### 6. Setup postgres
Create a file **"application.yml"** using the example **"application.yml.example"**:

    $ cp config/application.yml.example config/application.yml

Change **username**, **password** and **host** in application.yml".

    db.username: postgres
    db.password: postgres
    db.host: localhost

#### 7. Setup mailer
In the same file need setup data to mailer. In this project use the mailtrap.io to send emails.

    mailer.smtp.username: 'username'
    mailer.smtp.password: 'password'

#### 8. Create database and tables

    $ rails db:create
    $ rails db:migrate
    $ rails db:seed

#### 9. Run the application

    $ rails s

#### 10. Access the application in your browser

* The public page url is http://localhost:3000
* The public page url is http://localhost:3000/admins

# To contribute
We hope you are interested in contributing to **WALGPROG project**. We are waiting for you!

![i want you](https://upload.wikimedia.org/wikipedia/commons/c/c0/I_want_you.jpg)

#### 1. Fork
Access: https://github.com/TSIDW5/walgprog and fork it.

#### 2. Getting your fork
Access your git profile and find the WALGPROG repository.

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

