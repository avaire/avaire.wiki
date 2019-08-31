- [Decide what repo to deploy from](#Decide-what-repo-to-deploy-from)
- [The difference between Worker and Web dyno](#The-difference-between-Worker-and-Web-dyno)
- [How Apache2 Proxy treats APIs on Heroku](#How-Apache2-Proxy-treats-APIs-on-Heroku)
- [Hosting from source](#hosting-from-source)
  - [Prerequisites](#hosting-from-source-prerequisites)
    - [Software](#hosting-from-source-software)
  - [AvaIre](#hosting-from-source-avaire)
    - [Updating with Heroku](#hosting-from-source-avaire-deploy)
    - [Updating with Pull App](#hosting-from-source-avaire-deploy-pull)
      - [Small note](#hosting-from-source-avaire-deploy-note)
  - [Watchdog](#hosting-from-source-watchdog)
    - [Deploy method](#hosting-from-source-watchdog-deploy)
      - [Small note](#hosting-from-source-watchdog-deploy-note)
- [Hosting from a jar](#hosting-from-a-jar)
  - [Prerequisites](#hosting-from-a-jar-prerequisites)
    - [Software](#hosting-from-a-jar-software)
  - [AvaIre](#hosting-from-a-jar-avaire)
  - [Watchdog](#hosting-from-a-jar-watchdog)
- [Troubleshooting](#trouble-shooting)

<a name="Decide-what-repo-to-deploy-from"></a>
## Decide what repo to deploy from
AvaIre is officially supported on Heroku and can be run in numerous ways. Down below is a table that explains what each method can do and can't do.

| Type of deployment          | Deploy/update speed | Startup speed | Auto update-able | Access to source | Website files overhead | Two-in-one solution | Deploy button option |
|-----------------------------|---------------------|---------------|-----------------|------------------|------------------------|---------------------|----------------------|
| AvaIre from jar             | 1 minute            | 21 seconds    | No              | No               | No                     | No                  | No                   |
| Watchdog from jar           | 30 seconds          | 28 seconds    | No              | No               | No                     | No                  | No                   |
| AvaIre from official repo   | 3,5 minutes         | 21 seconds    | No              | No               | Yes [C]                | Yes [C]             | Yes                  |
| Watchdog from official repo | 30 seconds          | 28 seconds    | No              | No               | No                     | No                  | Yes                  |
| AvaIre from forked repo     | 3,5 minutes         | 21 seconds    | Yes [A]         | Yes [B]          | Yes [C]                | Yes [C]             | Yes                  |
| Watchdog from forked repo   | 30 seconds          | 28 seconds    | Yes [A]         | Yes [B]          | No                     | No                  | Yes                  |
| Website from official repo  | 2 minutes           | 18 seconds    | No              | No               | No overhead [D]        | No                  | Not yet              |
| Website from forked repo    | 2 minutes           | 18 seconds    | Yes [A]         | Yes [B]          | No overhead [D]        | No                  | Not yet              |

- [A] Auto-updates are done by using the update.sh script. Other methods require manually uploading updated files.
- [B] All except the jar methods have access to the source, only the applicable onces do this in a way that automatically deploys it to Heroku. 
- [C] The two-in-one method works by building AvaIre and cleaning up any files except the required onces to run AvaIre.jar. The website repo is later being cloned and build. Same script and buildpacks are used for the website repo.
- **The two-in-one method uses the avaire/website repo by default!** This can only be changed by manually editing the [buildpack-run.sh](https://github.com/avaire/avaire/blob/master/buildpack-run.sh) file.
- **Regardless of website repo** when the website repo is updated, no build is automatically triggerd. Only by manually hitting deploy OR when the avairebot repo is recieving and update and auto-deploy is enabeld.
- [D] No overhead as deploying from the website is the actual payload.

<a name="The-difference-between-Worker-and-Web-dyno"></a>
## The difference between Worker and Web dyno
- Worker
The worker dyno works only on AvaIre and Watchdog. It can run withoud the use of a ping/monitor service, but cannot recieve any web traffic what so ever. Great if you only want to run AvaIre and nothing of the website stuff.
- Web
The web dyno works on AvaIre, Watchdog and the website. It needs a ping/monitor service to keep alive. But it can recieve web traffic, making it able to serve API's and the website of AvaIre. By using the Apache2 config file, the proxy can be adjusted to serve multiple dashboards within the same app.

<a name="How-Apache2-Proxy-treats-APIs-on-Heroku"></a>
## How Apache2 Proxy treats APIs on Heroku
AvaIre used to serve soley her own API on Heroku, what is great if you want to host the front-end somewhere else. But for users who want to run both the website and the API on one dyno, it wouldn't work out.

Thanks to this [configuration](https://github.com/avaire/avaire/blob/master/avairebotapache2.conf) it's possible to access the api on: /avairebotapi/ while appending the specific information needed like stats. Navigating the website is also possible.

However this changes the way how we run AvaIre slightly. Instead of using the PORT env variable on AvaIre, we use the AVA_WEB_SERVLET_PORT env variable to override the port number (8080). The Apache2 proces uses the PORT env variable instead and serves the webpage and proxy.

As this change is small and doesn't sacrifice anything, it is important to note if you want to add more dashboards to AvaIre. For example by creating a plugin that serves a website, giving it a port that isn't taken (like 8081) and editting the Apache2 configuration file to proxy this trough.

<a name="hosting-from-source"></a>
## Hosting from source
> When you choose to host from source, it's recommended to get a GitHub account, as you can use this to fork the repo and keep AvaIre up to date more easily. 

<a name="hosting-from-source-prerequisites"></a>
### Prerequisites

> This guide assumes you already have a basic understanding of how Heroku works, how to fill in the config.yml file/environment variables and that you have a Heroku account.
>
> It's however not required to have a credit card linked to it, but it's recommended so you have enough hours to keep AvaIre working throughout the month ,and to use the mysql plugin that makes deploying alot easier. However you can still try a free service like gearhost and add the mysql login by using the env variables.

<a name="hosting-from-source-software"></a>
#### Software
 * No software is actually needed. Everything is done through the browser.

<a name="hosting-from-source-avaire"></a>
### AvaIre
When, using AvaIre from source, you are able to use the deploy button, and still have full control over the source, allowing you to make your own changes.
However, updating is slightly more complicated, as you need to make sure to get the changes to Heroku. There is a solution to this where we get back to in a bit.

Navigate to [AvaIre's repo](https://github.com/avaire/avaire) and click on the **deploy to Heroku** button.

After you're done filling in the environment variables, you can click on deploy. After your AvaIre is deployed on Heroku, click on Manage App.

Now you've successfully configured AvaIre on Heroku. You can see her logs by clicking on: **More** on the top right, followed by clicking on **View logs**. If you want to turn off AvaIre, click on **Resources**, followed by clicking on the pen, clicking on the toggle, and clicking on **confirm**.

To keep AvaIre up-to-date, go to [AvaIre's main repo](https://github.com/avaire/avaire) and click on **Fork**. Once it has been forked, go to your repo's settings and turn on the issues feature. This is to notify you of any merge conflicts if you're using Heroku Scheduler to update. 

Now go back to Heroku and click on **deploy** followed by clicking on **Connect to GitHub**, and login if necessary. Click on **Search** and connect the repo that you just forked.

Make sure the right branch is chosen (master in this case). You can click on **Enable Automatic Deploys**.

To make sure everything is still working, click on **Deploy Branch**, to start deploying from your own fork.

<a name="hosting-from-source-avaire-deploy"></a>
#### Updating with Heroku
> This part assumes you have a GitHub account, as well as a _working_ AvaIre hosted on Heroku.

Once deployment is successful, you need to create a [personal access token](https://github.com/settings/tokens) with public_repo permissions so Heroku can automatically update your repo. Once you create your personal access token, copy it to the GITHUB_SECRET_TOKEN variable in your Heroku app settings.

When that's done, copy part of the link to your main repo after `https://github.com/` (e.g `chaNcharge/avaire`) and paste it to the GITHUB_REPO environment variable in your Heroku app settings.

Then, go to Heroku Scheduler add-on settings by clicking on its link.

Add a new job, and set the command to `./update.sh`. You can change the other settings to your preference.

<a name="hosting-from-source-avaire-deploy-pull"></a>
#### Updating with Pull App
> This part assumes you have a GitHub account, as well as a _working_ AvaIre hosted on Heroku. This option is recommended if you want to manually review changes before updating.

Once deployment is successful, install the [Pull App](https://github.com/apps/pull) and login with GitHub.

You can choose to install on all repositories or only selected repositories. It's recommended you install on select repositories to keep things organized; In this case, check **Only select repositories** and select your fork. 

When you've selected your repository to install in, click **Install**.

Your fork should automatically update and merge with your repository. You can edit the `pull.yml` config in the `.github` directory to your preference. For example, if you don't want Pull to auto merge updates and you want to manually review them, you can change the `autoMerge` option from `true` to `false`.

<a name="hosting-from-source-avaire-deploy-note"></a>
#### Small note
If you changed some files in your fork, it's possible that you will have a merge conflict. If you are using Heroku Scheduler to update, an issue will be automatically created under your name in your repo's issue tracker. You have to manually fix this yourself by following the tips/FAQ GitHub gives you and merge it manually through the command line or GitHub desktop app.

<a name="hosting-from-source-watchdog"></a>
### Watchdog
When using Watchdog from source, you are able to use the deploy button, and still have full control over the source of Watchdog. Allowing you to make your own changes. You are however not able to change the source of AvaIre.

However, updating is slightly more complicated, as you need to make sure to get the changes to Heroku. There is a solution to this where we get back to in a bit.
As Watchdog downloads AvaIre.jar after it detects it's missing. This method will always give you the latest versions, without any hassle. Watchdog itself however still would lack updating itself.

Navigate to [Watchdog's main repo](https://github.com/avaire/watchdog) and click on the **deploy to Heroku** button.
After you're done filling in the environment variables, you can click on **deploy**. After your Watchdog instance is deployed on Heroku, click on **Manage App**.

Now you've successfully configured Watchdog on Heroku. You can see her logs by click on: **More** on the top right, followed by clicking on **View logs**.

If you want to turn off Watchdog, click on **Resources**, followed by clicking on the **pen**, then clicking on the button, and lastly click on **confirm**.

<a name="hosting-from-source-watchdog-deploy"></a>
#### Deploy method
> This part assumes you have a GitHub account, as well as a _working_ AvaIre hosted on Heroku.

To keep Watchdog up-to-date, after following the above method, go to [Watchdog's main repo](https://github.com/avaire/watchdog) and click on **Fork**.

Now go back to Heroku and click on **deploy** followed by clicking on **Connect to GitHub**, and login if necessary. Click on **Search** and connect the repo that you just forked.

Make sure the right branch is chosen (master in this case). You can click on **Enable Automatic Deploys**.

To make sure everything is still working, click on **Deploy Branch**, to start deploying from your own fork.

Once deployment is successful, install the [Pull App](https://github.com/apps/pull) and login with GitHub.

You can choose to install on all repositories or only selected repositories. It's recommended you install on select repositories to keep things organized; In this case, check **Only select repositories** and select your fork. 

When you've selected your repository to install in, click **Install**.

Your fork should automatically update and merge with your repository. You can edit the `pull.yml` config in the `.github` directory to your preference. For example, if you don't want Pull to auto merge updates and you want to manually review them, you can change the `autoMerge` option from `true` to `false`.

<a name="hosting-from-source-watchdog-deploy-note"></a>
#### Small note
If you changed some files in your fork, it's possible that you will have a merge conflict. You have to manually fix this yourself by following the tips/FAQ GitHub gives you on that pull and merging it manually through the command line or GitHub desktop app.

<a name="hosting-from-a-jar"></a>
## Hosting from a jar

<a name="hosting-from-a-jar-prerequisites"></a>
### Prerequisites

> This guide assumes you already have a basic understanding of how Heroku works, and how to fill in the config.yml file/environment variables.
>
> It's also required that you have a Heroku account.
> 
> It's however not required to have a credit card linked to it, but it's recommended so you have enough hours to keep AvaIre working throughout the month, and to use the mysql plugin that makes deploying alot easier. However you can still try a free service like gearhost and add the mysql login by using the env variables.

<a name="hosting-from-a-jar-software"></a>
#### Software

 * [Git](https://git-scm.com/downloads)
 * [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli#download-and-install)

> Make sure to [set a username in git](https://help.github.com/articles/setting-your-username-in-git/), as well as to login [into the Heroku CLI tool](https://devcenter.heroku.com/articles/heroku-cli#getting-started).

<a name="hosting-from-a-jar-avaire"></a>
### AvaIre

First, download the [AvaIre.jar](https://avairebot.com/nightly-build.jar), the [config.yml](https://raw.githubusercontent.com/avaire/avaire/master/src/main/resources/config.yml) the [constants.yml](https://raw.githubusercontent.com/avaire/avaire/master/src/main/resources/constants.yml) and the [Procfile](https://raw.githubusercontent.com/avaire/avaire/master/Procfile).
Put these all in a folder, then open within this folder git bash/commandprompt. Do the following to create a heroku application, set the buildpacks, etc.
```
git init
heroku apps:create NAMEHEROKUAPP --region eu
heroku addons:create jawsdb:kitefin
heroku buildpacks:set heroku/jvm
```
Replace NAMEHEROKUAPP with a name you like, lowercase only. Optionally you change the region to `us` if that's closer to your servers.

You can ether fill in the config.yml file, or set the env variables yourself by using:
`heroku config:set AVA_NAMEVARIABLE=VALUEVARIABLE`

So for setting the token, you would type in:
`heroku config:set AVA_DISCORD_TOKEN=myt0ken`

Here is [the list of all the environment variables AvaIre uses](https://github.com/avaire/avaire/blob/master/app.json).

To push your changes, do the following in the same terminal:
```
git add .
git commit -am "First commit!"
git push heroku master
```

Whenever you change some of the files, you only have to repeat the above part.

You can start AvaIre by doing:
`heroku ps:scale worker=1`

And stop her by doing:
`heroku ps:scale worker=0`

To tail the logs trough the terminal you can type in:
`heroku logs --tail`

Replace worker with web, if you want to host the API. Be sure to use [Kaffeine](http://kaffeine.herokuapp.com/) or [Uptime Robot](https://uptimerobot.com/) to keep the bot up. As Web dyno's will sleep after a certain amount of time.

<a name="hosting-from-a-jar-watchdog"></a>
### Watchdog

First, download the [Watchdog.jar](https://github.com/avaire/watchdog/releases), the [config.yml](https://raw.githubusercontent.com/avaire/avaire/master/src/main/resources/config.yml) the [constants.yml](https://raw.githubusercontent.com/avaire/avaire/master/src/main/resources/constants.yml) and the [Procfile](https://raw.githubusercontent.com/avaire/watchdog/master/Procfile).
Put these all in a folder, then open within this folder git bash/commandprompt. Do the following to create a heroku application, set the buildpacks, etc.
```
git init
heroku apps:create NAMEHEROKUAPP --region eu
heroku addons:create jawsdb:kitefin
heroku buildpacks:set heroku/jvm
```
Replace NAMEHEROKUAPP with a name you like, lowercase only. Optionally you change the region to `us` if that's closer to your servers.

You can ether fill in the config.yml file, or set the env variables yourself by using:
`heroku config:set AVA_NAMEVARIABLE=VALUEVARIABLE`

So for setting the token, you would type in:
`heroku config:set AVA_DISCORD_TOKEN=myt0ken`

Here is [the list of all the environment variables AvaIre uses](https://github.com/avaire/avaire/blob/master/app.json).

To push your changes, do the following in the same terminal:
```
git add .
git commit -am "First commit!"
git push heroku master
```

Whenever you change some of the files, you only have to repeat the above part.

You can start Watchdog by doing:
`heroku ps:scale worker=1`

And stop Watchdog by doing:
`heroku ps:scale worker=0`

To tail the logs trough the terminal you can type in:
`heroku logs --tail`

Replace worker with web, if you want to host the API. Be sure to use [Kaffeine](http://kaffeine.herokuapp.com/) or [Uptime Robot](https://uptimerobot.com/) to keep the bot up. As Web dyno's will sleep after a certain amount of time.

<a name="trouble-shooting"></a>
## Troubleshooting
 * Make sure you are logged in. You can log in with the `heroku login` command.
 * You can find your logs by typing: heroku logs --tail. It's recommended to start logging before pushing/starting your app.
 * You can run into problems if you didn't install all the requirements, double check your configs or check if skipped a command.
 * If you not sure why your bot keeps dying, turn off web dyno in the resources tab and start only the worker dyno.

Currently plugins are not yet officially supported. However by forking the repo and adding the plugin folder with the plugins.
**And by editting the [buildpack-run.sh](https://github.com/avaire/avaire/blob/master/buildpack-run.sh) to move the plugin folder one directory up before this [line](https://github.com/avaire/avaire/blob/master/buildpack-run.sh#L19) and moving it back one directory. Plugins can be ran like normal. If the plugin doesn't store data in the database, all configuration/changes after startup will be lost.

If you want to use the API for AvaIre, disable the worker dyno and enable the web dyno. Keep in mind that web dynos do not stay up forever and set themselves to sleep after 30 minutes of inactivity. You can use [Kaffeine](http://kaffeine.herokuapp.com/) or [Uptime Robot](https://uptimerobot.com/) to get around this.