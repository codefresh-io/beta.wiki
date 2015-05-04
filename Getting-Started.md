* [[Login|https://github.com/codefresh-io/beta/wiki/Getting-Started#login]]
* [Permissions](https://github.com/codefresh-io/beta/wiki/Getting-Started#permissions)
   * [Github](https://github.com/codefresh-io/beta/wiki/Getting-Started#github-permissions)
   * [Bitbucket](https://github.com/codefresh-io/beta/wiki/Getting-Started#bitbucket-permissions)
* [[Chrome extension for github|https://github.com/codefresh-io/beta/wiki/Getting-Started#chrome-extension-for-github]]
* [[Browse repos|https://github.com/codefresh-io/beta/wiki/Getting-Started#browse-your-repos]]
* [[Repo's settings|https://github.com/codefresh-io/beta/wiki/Getting-Started#repo-settings]]
   * [[Setting up launch configuration|https://github.com/codefresh-io/beta/wiki/Getting-Started#setting-up-launch-configuration]]
   * [[Setting up auto start script|https://github.com/codefresh-io/beta/wiki/Getting-Started#setting-up-auto-start-script]]
   * [[Environment variables|https://github.com/codefresh-io/beta/wiki/Getting-Started#environment-variables]]
* [[Launching repo's branch \ PR \ commit|https://github.com/codefresh-io/beta/wiki/Getting-Started#launching-repos-branch--pr--commit]]
   * [[Launch default branch|https://github.com/codefresh-io/beta/wiki/Getting-Started#launching-default-branch-master]]
   * [[Launch specific branch|https://github.com/codefresh-io/beta/wiki/Getting-Started#launching-specific-branch]]
   * [Launch commit](#launching-commit)
* [IDE and Terminal](https://github.com/codefresh-io/beta/wiki/Getting-Started#ide-and-terminal)
* [[Providing feedback|https://github.com/codefresh-io/beta/wiki/Getting-Started#providing-feedback]]
* [Things to know](https://github.com/codefresh-io/beta/wiki/Getting-Started#things-to-know)

## Login
Authenticate at http://beta.codefresh.io using your **GitHub** or **Bitbucket** account.

![login](https://dl.dropboxusercontent.com/u/7079908/public_images/Login.png)
## Permissions

Codefresh requires access permissions to your github / bitbucket repos in order:
* Fetch the code and spin it up in a container.
* Allow you to make local changes to the code inside the container, test it and commit back to your repo branch.

You can set the level of permissions as described below:
#### Github permissions
When you login the first time using your github credentials, github will prompt the below screen. By default codefresh will require access to:
* User info
* Individual (not org) private & public repos that you have a collaboration rights to.

**If you are part of any github org, codefresh will be able to access the org only if the org owner / admin grants access to codefresh.**

See [here](https://help.github.com/articles/requesting-organization-approval-for-your-authorized-applications/) for more info.

![github-permissions](https://dl.dropboxusercontent.com/u/7079908/public_images/github-permission.png)

#### Bitbucket permissions
When you login the first time using your bitbucket credentials, bitbucket will prompt the below screen. By default codefresh will require read and write access to:

* Individual private & public repos that you have a collaboration rights to.

![bitbucket-permissions](https://dl.dropboxusercontent.com/u/7079908/public_images/bitbucket-permissions.png)

## Codefresh for GitHub

Codefresh for GitHub is a chrome extension that lets you launch any version of any branch of your repo, including pull request, directly from your GitHub page.

You can install the extension from the [Chrome Web Store](https://chrome.google.com/webstore/detail/codefresh-for-github/bdbdcgnbjmoojfgeolbplollpmobjcge).

You can also watch a video that provides a brief introduction to the extension's functionality [here](https://www.youtube.com/watch?v=Fb0oYqBOOj4).

## Browse your repos

Browse your public & private repos in either grid or list view. Switch between views using the ![View-Mode](https://dl.dropboxusercontent.com/u/7079908/public_images/view-mode.png) button.
####**Grid view**
![browse-grid](https://dl.dropboxusercontent.com/u/7079908/public_images/Repo-Grid-View.png)
####**List View**
![browse-grid](https://dl.dropboxusercontent.com/u/7079908/public_images/repo-list-view.png)

## Repo Settings
Click on the ![Settings](https://dl.dropboxusercontent.com/u/7079908/public_images/settings-icon.png) button to get to the repo setting. In the repo settings you can:
* Configure the launch configuration
* Set the auto start script
* Set environment variables
* Configure the container open ports

#### Setting up launch configuration
![settings-autostart](https://dl.dropboxusercontent.com/u/7079908/public_images/settings-launchconfiguration.png) 
#### Setting up auto start script
![settings-autostart](https://dl.dropboxusercontent.com/u/7079908/public_images/settings-autostart.png) 
#### Environment variables
Add environment variables by entering the variable's name & value then click Add and save changes.
 
![environment-variables](https://dl.dropboxusercontent.com/u/7079908/public_images/environment-variables.png) 

you may change the environment variables also from within the IDE. For more info please refer to [IDE & Terminal](https://github.com/codefresh-io/beta/wiki/Getting-Started#ide-and-terminal)

## Launching repo's branch \ PR \ commit

You may choose to launch the default branch (master), specific branch or any individual commit (SHA).
#### Launching default branch (master)
Launch repo's master branch by clicking the in both repo's grid & list view

![gird-code](https://dl.dropboxusercontent.com/u/7079908/public_images/grid-code.png) 
![list-code](https://dl.dropboxusercontent.com/u/7079908/public_images/list-code.png) 

#### Launching specific branch
Browse repo's branches by clicking on the  ![branch-icon](https://dl.dropboxusercontent.com/u/7079908/public_images/branch-icon.png) button on the selected repo. In the repo's branch view click the 'Code' button on the selected branch

![branch-view](https://dl.dropboxusercontent.com/u/7079908/public_images/branch-view.png)

#### Launching commit
Click on the ![commit-icon](https://dl.dropboxusercontent.com/u/7079908/public_images/commit-icon.png) button on the selected branch to browse its commits. In the commits view select the commit and then click on the Code button.

![commit-view](https://dl.dropboxusercontent.com/u/7079908/public_images/commit-launch.png)

## IDE and Terminal
Use the IDE & Terminal interface to interact with your docker container. you can run the app, make local code changes and commit changes to your brunch using the terminal.

![IDE](https://dl.dropboxusercontent.com/u/7079908/public_images/IDE.png)

As of version 0.0.8 you may change the `launch configuration` settings and `environment variables` in the IDE. 
Open the launch setting dialog

![Open launch settings](https://dl.dropboxusercontent.com/u/7079908/public_images/open-launch-config-IDE.png)

Edit environment variable and launch settings

![Environment Variable](https://dl.dropboxusercontent.com/u/7079908/public_images/env-variable-IDE.png)

## Providing feedback
Feedbacks are more than welcome! We are looking forward to hear your feedback and promise to consider them in our backlog.
Please try to provide as much info such as 'what is it that you like or missing?', 'what is your environment', etc..

Please provide your feedback [here](http://goo.gl/forms/VsYVK7tnfl)
 
## Things to know

The private beta does not yet support all the features of our public Labs. Please note the following:

##### npm install

Unlike our public Labs beta, the private beta does not automatically run `npm install`. In order to run `npm install` automatically you may add this command to the auto start script as described [here](#setting-up-auto-start-script) or run it manually in the terminal. However, make sure to note the next section about `NODE_ENV`.

##### NODE_ENV

`NODE_ENV` is set to production. If you have `devDependencies` in your `package.json` that you want to install (to run tests, for example), make sure to explicitly set it to `development` in the repo setting. for more info go [environment variable](#environment-variables) section.

    NODE_ENV=development

##### Setting the port

A public port is exposed for you to test and is displayed at the top left in the following screenshot. However, the `PORT` environment variable is not currently being set. Make sure to explicitly set it in the [environment variable](#environment-variables) section..

    PORT=9000