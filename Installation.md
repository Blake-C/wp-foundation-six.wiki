Clone the project to your local machine to start a new project.

```sh
git clone --depth=1 https://github.com/Blake-C/wp-foundation-six.git name-of-your-project
```

To start a new project cd into name-of-your-project and delete the .git directory. Then run a new git init.

```sh
cd name-of-your-project
rm -r .git
git init
```

Commit the inital state of the project and push to the remote repo if one exists.

```sh
git add .
git commit -m "Initial Commit"
git push origin master
```