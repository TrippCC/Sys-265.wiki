Install git: sudo apt update

apt install git

git --version

Clone your Repo:
git clone https://github/username/nameofRepo

create new dir:
cd nameofRepo/
mkdir /SYS265
cd /SYS265
mkdir /docker
cd /docker

Copy 50-cloud/yaml cloud.cfg docker-compose.yml and hosts to the directory

echo "docker01 configuration" >> README.md
git add
git status
git config user.email youremail
git config user.name yourname
git commit -m "added a readme"
git push

check the repo on a browser to see if it worked

Recovering files that were deleted locally:

cat READMe.md
rm README.md
git checkout .
cat README.md

install git on mgmt01: https://git-scm.com/download/win

open it and cd Desktop/

clone the same repo as you did before

mkdir nameofRepo/SYS265/mgmt01
cd " / " / "

echo hostname >> README.md

cat README.md

Check git on browser to see if it worked

go back on docker:
git status 
git pull

Install git on web01
