Sometimes we test new code without wanting to distributed it to everyone. We'll post it this git repo first. This is how you can replace your global loki-launcher command with the latest from the git repo.


- checkout a copy: `git clone https://github.com/loki-project/loki-launcher.git`
- go into the new directory: `cd loki-launcher`
- change branch to dev: `git checkout dev`
- install it globally: `npm i -g`

now loki-launcher command will utilize the git version
