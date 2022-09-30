# 01 - **Node.js Stack**


01.1 **Install Node.js stack using default Ubuntu software repositories**

   1. Install Node.js: 
      1. Install: `sudo apt install nodejs`
      2. Check Version: `node -v` (for Ubuntu 22.04 LTS the output is `v12.22.9` just for example).

   2. Install NPM (Node.js Package Manager):
      1. Install: `sudo apt install npm`
      2. Check Version: `npm version` (for Ubuntu 22.04 LTS the output is following).

![image](https://user-images.githubusercontent.com/32877060/193165535-d2d9217d-31be-4dc4-8c0a-82c1f870711c.png)

01.1 **Install Node.js stack using SNAP**

   1. Remove Node.js: 
      1. Remove current install: `sudo apt remove nodejs`

   2. Remove NPM (Node.js Package Manager):
      1. Remove current install: `sudo apt remove npm`
      2. Remove files: `sudo apt autoremove`

   1. Install Node.js: 
      1. Install: `snap install node --classic`
      2. Check Version: `node -v` (for Ubuntu 22.04 LTS the output is `v16.17.1` just for example).
      3. Check Version: `npm version` (for Ubuntu 22.04 LTS the output is following).


![image](https://user-images.githubusercontent.com/32877060/193170437-da0a8896-d9be-4198-b0e7-8a04c7c92e93.png)
