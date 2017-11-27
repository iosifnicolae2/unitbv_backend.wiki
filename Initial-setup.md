## Install recommended softwares:
  - `Docker CE(stable)`: https://store.docker.com/editions/community/docker-ce-desktop-windows (if you don't have Windows 10 please use this link: https://docs.docker.com/toolbox/toolbox_install_windows/)
  - `Github for Desktop`: https://desktop.github.com/
  - `Atom`: https://atom.io/
  - `Git-scm`: https://git-scm.com/
  - `Node.js`: https://nodejs.org/en/
--- 

## Clone repository locally:
Tutorial: https://drive.google.com/open?id=1bJKrp5DBY9z2AUBBvdc3oab3LRGUoEZj
  - Create a folder named `workspace`
  - Open the above folder then press right click, then tap on `Git Bash here`

##### Generate a SSH key
- Run the following command: `ssh-keygen -t rsa -b 4096 -C "your_email@example.com"`
- Press ENTER for each option
- Run the following command: `eval $(ssh-agent -s)`
- you can find more information <a href="https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/#platform-windows">here</a>

#### Link created SSH key with Github account
   - open the following link in your browser: https://github.com/settings/keys
   - run the following command in `Git Bash`: `clip < ~/.ssh/id_rsa.pub`
   - Press `New SSH key` on Github settings page and the paste the content from your clipboard in `Key` field 
#### Clone the repository
  - Paste the following command in `Git Bash` terminal: `git clone git@github.com:iosifnicolae2/unitbv_backend.git`
---
## Start the software
- run the following command in `Git Bash` terminal: `./scripts/start.sh`
- if Docker requires some permissions let the Windows to allow them

After you run `./scripts/start.sh`:
 - you can run `docker-compose ps` and you should have a list of containers like here: https://tppr.me/uNmdh
 - you can access `Mongo Express` at http://localhost:47935 (username: admin, password: `yt87uga9fy98asf89yasyf`)
 - your instances should be live at http://localhost:48596
