# Run locally
To run WALGPROG locally follow these instructions:

**Obs.:** Commands started with $ are runned on terminal without super user (sudo).

#### 1. Requirements
Firstly install these packages:

* nodejs
* libpq-dev
* postgresql
* postgresql-contrib
* imagemagick

Now install bundler and rails gems using the commands below:

    $ gem install bundler
    $ gem install rails

#### 2. Create a new folder and access it:
Use the commands below to create and access the new folder:

    $ mkdir Workspace
    $ cd Workspace

#### 3. Clone the project
Clone the walgprog project:

    $ git clone https://github.com/TSIDW5/walgprog.git

#### 4. Access the project folder

    $ cd walgprog

#### 5. Install dependencies
Install ruby gems:

    $ bundle install

#### 6. Setup postgres
Create a file **"application.yml"** using the example **"application.yml.example"**:

    $ cp config/application.yml.example config/application.yml

Change **username**, **password** and **host** in "application.yml".

    db.username: postgres
    db.password: postgres
    db.host: localhost

#### 7. Setup mailer
In "application.yml" is necessary setup data to mailer. In this project is used the [mailtrap.io](https://mailtrap.io/) to send emails.

    mailer.smtp.username: 'username'
    mailer.smtp.password: 'password'

#### 8. Create database and tables

    $ rails db:create
    $ rails db:migrate
    $ rails db:seed
    $ rails db:seed:cities
    $ rails db:seed:institutions

#### 9. Run the application

    $ rails s

#### 10. Access the application in your browser

* The public page url is http://localhost:3000
* The public page url is http://localhost:3000/admins

# To contribute

If you have interesting to contribute for this project, please access [this page](https://github.com/guiRibas/walgprog/wiki/Contribute-to-the-app).