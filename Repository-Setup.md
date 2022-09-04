# Setting Up Your Repository

### Create Your GitHub Account
Create a GitHub account with your **NYU email** [here](https://github.com/join) if you don't have one already.

### Create and Configure a Repository for Application Security
You should create a **PRIVATE** repository on called `appsec-$TERM`, where `$TERM` is something like `SP21` or `FA22`. For example, for Fall 2022, your repo name should be `appsec-FA22`. Note that this is the name that is referred to as `<yourreponame>` in the section below. If you don't comply with this naming, the Autograder will fail to clone your repo for grading. 
  
### Adding Collaborators
You should add course staff as a collaborator to your repository, to make the collaboration smoother:
  *  **va2330** 
  *  **TBD**
  *  **TBD**


### Setting up Your Private Keys

To work efficiently with GitHub, you will need to set up your private keys. This will save you a lot of time throughout the semester. Try to create your SSH keys and add to your GitHub account using this tutorial from [GitHub's website](https://docs.github.com/en/authentication/connecting-to-github-with-ssh).

### Adding Submodule

During the semester, some files will be given to you. Instead of giving instructinos to copy-paste every file, you can easily add submodule so that as I update the course repoitory with the codes, you get them with a single command. 
Add the submodule using the following command after replacing `<yourusername>` with your usernamea and `<yourreponame>` with your repository name: 

``` shell
git clone git@github.com:<yourusername>/<yourreponame>.git
cd <yourreponame>
git submodule add https://github.com/va2330/appsec-fall22 
git add .
git commit -m "Adds submodule."
git push origin main
```

### Updating Submodule

During the semester if you want to update the submodule (as I publish new files in it), you can use the following command:

```
git submodule update --remote
```