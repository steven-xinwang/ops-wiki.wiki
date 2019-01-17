## add ssh
```
ssh-keygen -t rsa
cat ~/.ssh/id_rsa.pub
```
Add the public key to Gitlab profile -> settings -> Access Keys

## test SSH
ssh -i /path/to/key ubuntu@server.com

## git command
```
git config --global user.name "XXX"
git config --global user.email "xxx@xxx.com"
git config --global --list

## git remote
git remote -v
git remote rm origin
git remote add origin git@github.com:xxx/xxx.git

git clone git@github.com:xxx/xxx.git
git pull
git commit -am "comment"
git push origin master
```

## deploy new version to gitlab branch
```
git checkout development
git pull origin development
```

Copy the new code folders
```
git add .
git commit -m "XXX"
git push origin development
```

In Gitlab, request merge to master
Merge to master which will fire the CD process.