# Week 2 Linux Hardening Assignment

For this assignment we were asked to add new security controls to our fresh Ubuntu system, as well as some new users with different security protocols for each.

## UFW Firewall rules 

Using the commands shown below I was able to add port 22 for remote access via PuTTy as well as a rule for incoming connections from port 80:

![](https://user-images.githubusercontent.com/47860561/127905879-07c2a98b-3ebb-4b02-ab77-f26bfc566529.png)

In the next screenshot you can see me block the IP address 10.0.5.150 using the following commands:

![](https://user-images.githubusercontent.com/47860561/127908539-87fe490f-372c-46c4-985a-62692d498c60.png)

## Installing Logwatch