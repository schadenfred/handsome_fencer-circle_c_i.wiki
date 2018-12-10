If you don't have an account with Digital Ocean already, you can sign up here using my referral code, which I would appreciate:

[Sign up for Digital Ocean using referral code](https://m.do.co/c/4acd7bb75919)

Alternatively you may sign up without my referral code using this link:

[Sign up without using referral code](https://cloud.digitalocean.com/registrations/new) 

Once you've signed up:

1) Create a droplet using the ui or by following this link: [create droplet](https://cloud.digitalocean.com/droplets?i=ab6001).  


2) Under "Choose an image" select "One-click apps"

3) Select the image that looks something like Docker 18.xx.xx~ce~3 on 18.04.

4) Under "Choose a size" for standard droplets, choose whatever you like. Most applications will be fine with the $5 droplet.

5) Choose whichever data center region you like. 

6) Under "Add your SSH keys", add a new key. I recommend calling it "digitaloceanssh." If you haven't generated a key before, Github has an excellent guide for first [checking for existing keys](https://help.github.com/articles/checking-for-existing-ssh-keys/) and then [generating a new one](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/) if none exist.

7) Under "Finalize and Create," let's give our droplet the same name as our app, "sooperdooper." And then create it, and wait for Digital Ocean to redirect you to the page for that droplet. 

8) Click on the ip address in the page for the newly generated app, which should save it, go back to the terminal we are running the HFCI CLI in, and paste it in. For example if your server ip address is "ip address of your server 68.183.213.16D
" do:

```
ip address of your server 68.183.213.16D
```

9) Hit enter. 

```
You will need an account with Docker, which can be created at hub.docker.com. Once you have your account, please provide the email associated with it here: 
```

If you already have an account, please add your username and password. If not, sign up for Docker Hub and [create an account here](https://hub.docker.com/).

Once you have your account, please provide the email associated with it here: 






