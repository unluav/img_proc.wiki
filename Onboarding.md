# Connecting to the Server and X11 Forwarding

In order to work remotely (which you will quite often), you will need to be able to SSH in to our development server. Don’t worry if you don’t know what this means or does. For now, follow the steps below that correspond to your operating system.

___Note: You will need a development account username and password to connect to the server. Contact your team lead if you don't have a development account.___

## Mac or Linux

To connect to the development server, run the following command.

`ssh server.unluav.com:22 -x`

Enter your username and password when prompted. You are now connected to the server.

## Windows

### PuTTY

To connect to the development server, you will need an SSH client called PuTTY ([download](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)). Once downloaded, follow the steps below to configure PuTTY for connecting to the server.

1. In the Session tab, enter `server.unluav.com` in the Host Name field
2. Under the Connection tab, expand the SSH tab and select the X11 tab
3. Ensure `Enable X11 forwarding` is selected
4. In the Session tab, enter `unluav_dev` in the Saved Sessions field
5. Click Save
6. Click Connect

You are now connected to the server. To connect to the server in the future, simply double-click on `unluav_dev` in the list of saved sessions.

### X11 Forwarding

Now that you're connected, you need a way to view demos and tests real-time. Xming is a tool that allows the development server to open up a video window over an SSH connection so you can watch the live demos, albeit at ~2 fps. Follow these steps to download and install Xming.

1. Download Xming [here](https://sourceforge.net/projects/xming/)
2. Select the big green download button
3. Run the executable and follow the prompts up to the ‘Select Components’ section
4. Be sure at least the following are selected: `XLaunch wizard - frontend for Xming`, `Run utility - start programs with hidden console window`, and `Normal PuTTY Link SSH client`
5. Continue to follow the prompts until Xming is installed

___Note: From this point on, any time you SSH into the development server, you will need to start Xming by running the Xming executable. The exception to this is if you are not doing any work on the development server that requires image display.___