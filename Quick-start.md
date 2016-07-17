This document guides you on how to setup all Acio.js components and get the first result for a sample job.

# Dependencies and start-up
## OSX & Linux

```
# Clone Acio.js jobs server and the management panel repositories.
mkdir ~/aciojs; cd ~/aciojs
git clone git@github.com:joseconstela/acio-js.git
git clone git@github.com:joseconstela/acio-js-panel.git

# Install MeteorJS
curl https://install.meteor.com/ | sh

# Install the Jobs Server dependencies
cd acio-js; npm install
```

All done, you can now start both applications.

```
# For the jobs server, run:
cd ~/aciojs/acio-js; npm start

# For the management panel, run:
cd ~/aciojs/acio-js-panel; meteor --settings settings.json
```

## Windows 
Guide not available, yet.

# Creating the first job
Open the management panel in your browser. By default, MeteorJS should be running at [localhost:3000](http://localhost:3000).

The management panel is running in demo mode - as enabled in [settings.json](https://github.com/joseconstela/acio-js-panel/blob/master/settings.json) - so you can login automatically.

In the main menu, click ```Jobs``` and then ```Create a new job```. Fill the form with your job information. Use the following file contents for the job's code: https://github.com/joseconstela/acio-js-demo-tsp/blob/master/tsp.js

Go back to the job's listing page and click on ```Start``` on your new job.

# Executing the job

At this moment, whenever a browser loads the library, and it points to your jobs server, your job will start executing and you will start getting the first results.

The management panel already have the library embedded, so to make it start working simply visit the ```Demo``` page.

# Collecting results
Go to the jobs listing page, and click on ```See results```