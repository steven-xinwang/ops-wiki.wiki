## add ssh
```
ssh-keygen -t rsa
cat ~/.ssh/id_rsa.pub
```
Add the public key to Gitlab profile -> settings -> Access Keys

## git command
```
git config --global user.name "XXX"
git config --global user.email "xxx@xxx.com"
git config --global --list

git remote add origin git@github.com:xxx/xxx.git

git clone git@github.com:xxx/xxx.git
git pull
git commit -am "comment"
git push origin master
```