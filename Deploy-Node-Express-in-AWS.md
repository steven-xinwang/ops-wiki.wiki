## Start AWS Instance

## Enable port 22 for AWS Instance

## Change key.pem Permissions
```
chmod 400 your-key.pem
```

## Connect to AWS via SSH
```
ssh -i path-to/your-key.pem ubuntu@ec2-13-211-86-xxx.ap-southeast-2.compute.amazonaws.com
```

## Add a New Sudo User
Use the adduser command to add a new user to your system.
```
$ sudo adduser username
```