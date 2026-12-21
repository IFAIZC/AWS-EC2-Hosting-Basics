# AWS-EC2-Hosting-Basics[Hosting a static website on EC2 step by step.md](https://github.com/user-attachments/files/36673695/Hosting.a.static.website.on.EC2.step.by.step.md)
# Hosting a static website on EC2: step by step

Irfan · 22 December 2026

## The big picture

You rent a computer from AWS (an **EC2 instance**), log in to it from your Mac (**SSH**), install a web server (**Apache**) and give it your page. A firewall (the **security group**) decides who can reach it.

## 1. Launch the instance

In **EC2 → Instances → Launch instances**, choose:

- **Name:** anything you like.
- **Image:** Ubuntu, the operating system the server runs.
- **Instance type:** t3.micro, a small server.
- **Key pair:** create or select one and keep the `.pem` file safe. It proves that it’s you.
- **SSH rule (port 22):** your own IPv4 address with `/32`, so only you can try to log in.
- **HTTP rule (port 80):** `0.0.0.0/0`, so anyone can visit the site.

To find your IPv4 address, run this on your Mac:

```
curl https://checkip.amazonaws.com
```

## 2. Connect with SSH

Copy the instance’s **Public IPv4 address**. In your Mac Terminal, go to the folder with your key, then run:

```
chmod 400 your-key.pem
ssh -i your-key.pem ubuntu@PUBLIC_IP
```

- `chmod 400` makes the key readable only by you. SSH refuses keys that others can read.
- `ssh` opens a secure connection to the server.
- `-i` means identity file, which is your key.
- `ubuntu` is the username on Ubuntu servers.

Type `yes` the first time. You’re in when the prompt starts with `ubuntu@ip-`.

## 3. Install the web server

Run these **on the server**:

```
sudo apt update
sudo apt install -y apache2
```

- `sudo` runs the command as administrator.
- `apt update` refreshes the list of available software.
- `apt install -y apache2` installs Apache and answers yes to the confirmation.

Apache starts by itself. Check it with `sudo systemctl status apache2` (press `q` to leave).

## 4. Copy your page to the server

Run this **on your Mac**, in a new Terminal window, from your key folder:

```
scp -i your-key.pem ~/Downloads/index.html ubuntu@PUBLIC_IP:~
```

`scp` copies a file over SSH. The `:~` at the end puts it in your home folder on the server.

## 5. Publish the page

Run this **on the server**:

```
sudo cp ~/index.html /var/www/html/index.html
```

`/var/www/html` is the folder Apache shows to visitors. `cp` copies your page there, replacing the default welcome page.

## 6. Visit your site

Type `http://PUBLIC_IP` into the browser. Use `http`, because the server has no HTTPS certificate yet.

## If it doesn’t load

- **SSH hangs:** check that the SSH rule has your current IPv4 address.
- **Site keeps loading:** check the HTTP rule and that you have the right instance’s IP.
- **Works on your phone but not your Mac:** check the browser. Brave can upgrade `http` to `https`; turn that off for this site in Shields.

## When you’re done

Use **Instance state → Stop instance** to stop paying for running time. Storage can still use credits. The public IP usually changes when you start it again.
