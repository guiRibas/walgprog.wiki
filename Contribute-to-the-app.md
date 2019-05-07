We hope you are interested in contributing to **WALGPROG project**. We are waiting for you!

#### 1. Fork
Access https://github.com/TSIDW5/walgprog and fork it.

#### 2. Getting your fork
Access your git profile and find the WALGPROG repository.

#### 3. Cloning your fork
Clone the project in a folder of your preference to start developing:

    $ git clone https://github.com/yourUser/walgprog.git

#### 4. Enter in your fork

    $ cd walgprog

#### 5. Adding reference to main WALGPROG repository

    $ git remote add upstream https://github.com/TSIDW5/walgprog.git

Show all repositories in your git instance with this command:

    $ git remote -v

Result will show remotes like this:

    origin	git@github.com:yourUser/walgprog.git (fetch)
    origin	git@github.com:yourUser/walgprog.git (push)
    upstream	git@github.com:TSIDW5/walgprog.git (fetch)
    upstream	git@github.com:TSIDW5/walgprog.git (push)

Where:

1. The **origin** is your fork. So, you have read and write access on this remote.
2. The **upstream** is the reference to main WALGPROG repository. So, you only have read access on this remote.

## Developing your contribution

**1. Go to the master branch**

    $ git checkout master

**2. Update the origin and upstream repositories**

    $ git pull upstream master && git push origin master

**3. Create a branch to develop your contributions.**

Define a name that reminds what you are developing.

    $ git checkout -b name-your-branch

**4. Run the tests and check if all tests are green.**

    $ Bundle exec rspec
    $ rspec

## Sending Pull Request
Pull Request (PR) is used after developing to send a request to add contribution in the main repository. 

**1. Add all changes**

    $ git add .

**2. Commit and set message to define what was done**

    $ git commit -m "message"

**3. Update your local repository from upstream**

    $ git checkout master
    $ git pull upstream master

**4. Rebase your branch**

    $ git checkout your-branch
    $ git rebase master

**5. Send your contribution to your repository**

    $ git push -u origin your-branch