# Install Prerequisite Softwares
### Linux
1. Install git: 
    ```
    sudo apt-get update
    sudo apt-get install git
    ```
1. [Install NPM](https://nodejs.org/en/download/package-manager/):
    ```
    curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
    sudo apt-get install -y nodejs
    sudo apt-get install -y build-essential
    ```
1. Install Node.js:
    ```
    sudo npm install --global n
    sudo n latest
    ```

### MacOS
1. [Install Brew](brew.sh)
    ```
    /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
    ```
1. Install git
    ```
    brew install git
    ```
1. Install NPM and Node.js
    ```
    brew install node
    ```

### Windows
1. Download and install Git [here](https://git-scm.com/download/win)
1. Download and install NPM and Node.js [here](https://nodejs.org/en/download/)

# Running
1. Install dependencies
    ```
    npm install
    ```
1. Start the server
    ```
    npm run start:web
    ```
1. Enyoy