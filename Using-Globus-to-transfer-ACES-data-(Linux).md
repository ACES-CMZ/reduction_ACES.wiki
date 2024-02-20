# Getting started
### Joining & navigating
The first step is to give Adam Ginsburg or Dan Walker your email address. Once added, you will receive an invitation to our `ACES` group. Follow the link and register to join the group. Once this has been approved, you should see `ACES` under the `Groups`. If you navigate the the "Endpoints" tab, you should see `ACES-HPG`.

To navigate the directories containing ACES data and related products, go to `File Manager > Collection:ACES-HPG > Path:/` and you should see this:

![](https://github.com/d-l-walker/ACES_personal/blob/main/wiki_images/Screenshot%202022-02-02%20at%2017.01.34.png)

### Setting up a personal endpoint
In order to download and upload files you need to set up a personal endpoint on the machine that you will be using to inspect/reduce the data. The installation instructions can be found here: [https://docs.globus.org/how-to/globus-connect-personal-linux/#globus-connect-personal-cli](https://docs.globus.org/how-to/globus-connect-personal-linux/#globus-connect-personal-cli). To summarise, you should run the following from the command line:

`wget https://downloads.globus.org/globus-connect-personal/linux/stable/globusconnectpersonal-latest.tgz`

`tar xzf globusconnectpersonal-latest.tgz`

`cd globusconnectpersonal-x.y.z`

`./globusconnectpersonal`

This will then take you through the steps to log in and set up your personal end point.

### Connecting your personal endpoint
Your personal endpoint needs to be online any time you want to transfer files to/from the `ACES-HPG` endpoint. This can be done via:

`./globusconnectpersonal &` (GUI)

or

`./globusconnectpersonal -start &` (no GUI)

### Using the Command Line Interface (CLI)
File transfers using Globus can be done via web browser. If you'd prefer to do things directly from the command line, you can install the CLI Python package: [https://docs.globus.org/cli/](https://docs.globus.org/cli/).

# Transferring data
### Using the web browser
_Note: You can do this from any browser on any machine. As long as your personal endpoint it connected, you can use a different machine to submit the transfer request to your endpoint._

To transfer file(s) from the `ACES-HPG` endpoint to your personal endpoint:
* Go to the file manager tab and navigate to the relevant path on `ACES-HPG`
* Select the file(s) you wish to transfer and select "Transfer or Sync to ..." on the right-hand pop-out pane.
    * Note: all EB folders can be found in `/rawdata/2021.1.00172.L/science_goal.uid___A001_X1590_X30a8/group.uid___A001_X1590_X30a9/`
* Select your personal endpoint and the destination directory, then hit the "Start >" button to initiate the transfer request. (In the examples below, my personal endpoint is called `ACES_QA`.)

![](https://github.com/d-l-walker/ACES_personal/blob/main/wiki_images/Screenshot%202022-02-03%20at%2011.48.55.png)

To transfer file(s) from your personal endpoint to the `ACES-HPG` endpoint:
* Follow the same same steps as above, but using `ACES-HPG` as the destination endpoint (see below image as an example). 
* **You must choose the `/upload/` folder as your destination on `ACES-HPG`**. This is the designated folder for uploading re-imaged or re-calibrated files, and the only folder for which you have write permissions.
* To keep things tidy, please upload a folder titled `member.uid___A001_X15a0_XYZ/` or similar, that contains all of the relevant products to be ingested.
* Once your files have been uploaded, Adam will then move them to the appropriate directory that contains the original pipeline products.

![](https://github.com/d-l-walker/ACES_personal/blob/main/wiki_images/Screenshot%202022-02-03%20at%2011.49.43.png)

### Using the CLI
You can also transfer files directly from the command line using the CLI. You can find some examples on our [our other wiki page here](https://github.com/ACES-CMZ/reduction_ACES/wiki/Script-and-instructions-to-access-ACES-data-using-the-Globus-Command-Line-Interface-(CLI)), as well as the [official CLI documentation](https://docs.globus.org/cli/examples/). Again, if you are uploading files to `ACES-HPG`, **make sure to use the `/upload/` folder as your destination.**