![hero-img_waves](https://github.com/DarrenOfficial/zipline-dp/assets/55406094/2452434c-5e65-425c-b6b7-6a3933fa8b05)
# Read me

This note is intended for maintainer of nord.dpaste.org / dpaste at is core is still a Pastebin, nord.dpaste.org is a file sharing / image uploader based on [Zipline](https://zipline.diced.sh/). [dpaste.org](https://dpaste.org) is public, anyone can use. [nord.dpaste.org](https://nord.dpaste.org) is private invite only file sharing.


## Getting Started
### Building & running from source
I mean, who uses docker when you can deploy a bunch of VMs?

Intended for Debian. Also assumes you are root user. Also assumes that you already got Git installed.

> This section requires [nodejs](https://nodejs.org/) (v18 (or current LTS) or later), [yarn](https://yarnpkg.com/).

#### Installing Node
##### 1. Download and import the Nodesource GPG key
```bash
apt-get update
apt-get install -y ca-certificates curl gnupg
mkdir -p /etc/apt/keyrings
curl -fsSL https://deb.nodesource.com/gpgkey/nodesource-repo.gpg.key | gpg --dearmor -o /etc/apt/keyrings/nodesource.gpg
```
##### 2. Install Recommended Node (At the time of writing Node 18.)
```bash
NODE_MAJOR=18
echo "deb [signed-by=/etc/apt/keyrings/nodesource.gpg] https://deb.nodesource.com/node_$NODE_MAJOR.x nodistro main" | sudo tee /etc/apt/sources.list.d/nodesource.list

apt-get update
apt-get install nodejs -y
```

#### Installing Yarn
##### Add Yarn Repo
```bash
curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
```
##### Install Yarn
```bash
apt-get update
apt-get install yarn
```

### Building & running from source 2?
Wait, I already said that, lets actually built and run it from source for real.

First, we go home.
```bash
cd /home/
```
##### Pull the latest repository from Git
```bash
git clone https://github.com/darrenofficial/zipline-dp
cd zipline-dp
```
###### Install dependency
```bash
yarn install
```
### STOP!, We need to fill the ENV since this is the first time. 🗡️ 

Go ahead, run
```bash
mv .env.local.example .env.local
```
Then use your favourite editor to edit the file.
```bash
vi .env.local
```
> After installing, please edit the .env.local file and find the line that says SECRET=changethis and replace changethis with a random string.
>
> Ways you could generate the string could be from a password managers generator, or you could just slam your keyboard and hope for the best.

RTFM! https://zipline.diced.sh/docs/guides/variables

### START!, now let's continue 💃🏼 

```bash
yarn build
yarn start
```

### Default administrator password
After setting up Zipline for the first time, you may login to the dashboard with the username `administrator` and the password `password`.

## Updating
To update from source, you can simply run:
```bash
git pull
```
Yarn Install & Build.