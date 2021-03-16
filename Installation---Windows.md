# Before You Begin
1. Make sure you have installed [Node.js](https://www.guru99.com/download-install-node-js.html) v14 or higher, [Git](https://www.linode.com/docs/development/version-control/how-to-install-git-on-linux-mac-and-windows/) and [MongoDB](https://medium.com/@LondonAppBrewery/how-to-download-install-mongodb-on-windows-4ee4b3493514).
2. Clone this repository with `git clone https://github.com/Hadi-Koubeissi/ManageGift.git`.
3. Run cd ManageGift to move in the folder that Git has just created.

# Edit the config file
You need to clone the `config.sample.js` file and to rename it to `config.js`. You will then have to complete it with your informations.

# Install dependencies
1. Open an **ADMIN** command prompt, or PowerShell.
2. Run the following command `npm install -g --production windows-build-tools`.
3. And to install all the others dependencies, run `npm install --production`.

# Launch the bot
1. Run `npm i` to install all package.
2. Run `npm install -g pm2` to install PM2.
3. Run `pm2 start index.js` to run the bot.
4. Enjoy it :)!