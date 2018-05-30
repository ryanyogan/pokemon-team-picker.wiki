### Day 01
---
Today will be the easiest form of homework, that I can promise you :)

Summary
Day one will be summarized in slides available here:

https://docs.google.com/presentation/d/1iGO7QlI-LE0k7QfiNZfncVVtjtA-ia1OUOUU630xIAw/edit?usp=sharing

Homework
Complete the videos on the slides

Please complete the 4 videos on the slides by next Monday (https://docs.google.com/presentation/d/1iGO7QlI-LE0k7QfiNZfncVVtjtA-ia1OUOUU630xIAw/edit?usp=sharing\

It is important that you spend the 10 minutes to understand the fundamentals, the why, and make sure it clicks. I recommend checking out https://graphql.org as well, a little reading will set you up for success down the road!

Machine Configuration
There are several requirements we need to get on your machine so you may follow along with this class. Although you are free to use whatever editors, environments, forms of caffeine you would like, to keep the class going at a fun pace it is recommended that you configure your machine as follows: (This is a nice way of saying, please do not stop the class trying to figure out how to get Prettier to auto-save in Emacs, pretty please!)

Node Environemnt (If you do not have Node.js version 8.x or higher)

I recomend that you leverage Node Version Manager, which can be found at https://github.com/creationix/nvm
To install, simply paste the following command into your terminal/shell:
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.11/install.sh | bash
Please then run nvm install 8.9.1 which will download Node.js version 8.9.1

Please then run nvm alias default 8.9.1 to set your default Node.js version for all shells (this will not Impact Procore, our app likes version 8.x at the moment). A small test of nvm ls will show you what versions you have installed, and most notable your default. You may also perform a sanity check at anytime via node -v

Package Managers

We are going to be using Yarn, if you do not have Yarn installed, npm i -g yarn will install yarn via NPM, please note that is short hand syntax for npm install global yarn
Version Control

I am going assume you already have Git installed on your machine, if you do not, brew install git will add it assuming you are using https://brew.sh/ (Homebrew) on your Mac. For Windows machines if you do not have Git installed please see the teacher before the class!

Clone the repository! Time to pull down that app, and start playing with some Pokemon!

git clone git@github.com:ryanyogan/pokemon-team-picker.git

Change into the new app directory, cd pokemon-team-picker

Although the Master branch is always great, I want you to start at the basics. We stripped out much of the original App, however will be rebuilding some of the functionality. This entire course will focus on adding features in incrementally (Agile!). If there is one thing I cannot stand, is receiving an app that is 99% done, and simply talking about theory. We will be doing a lot of live coding, and a little homework ;) Okay I went off the rails there for a minute... Please check out the DAY-01 branch, via git fetch --all && git checkout DAY-01-START

Now that you have cloned the app, let's install the dependencies! Run a quick yarn install in the root directory of the application, go grab a coffee, 45 minutes later all 1.98M JS dependencies should be installed. I kid; I kid...

Let's fire up the app! In the root directory run yarn start after some Webpack output in the console, your Chrome browser should open a new tab running our application at http://localhost:3000 click around, check out the console, notice how simple the app is? That is intentional to start!

Editor and Configuration

It is highly reccomended that you use Visual Studio Code for this course, you may obviously use whatever you would like, however if you want a similar experience to the rest of the class, and the instructor, give the following a go!

Install Visual Studio Code, https://code.visualstudio.com/

Open up Visual Studio Code, please hit CMD + SHIFT + P and type Extensions, select "Install Extensions"

Please install the following Extensions

Babel JavaScript (Michael McDermott) Required

Dracula Theme (if you like what I am currently using) Optional

ESLint (Dirk Baeumer) Required

GraphQL for VSCode (Kumar Harsh) Required

Jest (Orta) Optional

Prettier (Esben Petersen) Optional (but highly encouraged)

React-Native/React/Redux snippets (EQuimper) Optional Snippets (you will like)

vscode-icons (Roberto Huertas) Optional

YAML Suppert (Red Hat) Optional

Auto Close Tag (Jun Han) Optional (Save some calories)

DotENV (mikestead) Optional (we will use .env files for prod deploys)

Once you have installed these extensions, instead of giving VSCode a "Reload," simply kill the entire app CMD+Q

Now inside the root directory of our application, run code . which will open Visual Studio Code, with all of the files in our application. Let it boot up ESLint and the other tools for a moment or two, off to the races!

Development Tools

Chrome Browser Required

Please install the following Chrome Extensions

https://chrome.google.com/webstore/detail/apollo-client-developer-t/jdkknkkbebbapilgoeccciglkfbmbnfm?hl=en-US

https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi?hl=en

GraphiQL Playground Required

https://github.com/prismagraphql/graphql-playground/releases (Electron App)
GraphQL CLI

npm i -g graphql-cli
Request Helper (curl works, but let's make life eaiser)

My personal favorite: https://httpie.org/ <- CLI
Everyone elses favorite: https://www.getpostman.com/ <- Electron GUI