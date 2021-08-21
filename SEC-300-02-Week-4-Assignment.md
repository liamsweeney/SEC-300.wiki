# SEC-300-02 Week 4 Assignment

## Using Windows AppLocker

The below image shows the folder in the Local Security Policy utility that contains AppLocker and it's settings:

![](https://user-images.githubusercontent.com/47860561/130291414-dff8b830-7ac6-4c1d-876e-07a774c22949.png)

To set the rules for each tab I would right click and set the default rules for each as show below:

![](https://user-images.githubusercontent.com/47860561/130292360-9adbb145-d049-4ba1-bfa9-690610fb990a.png)

![](https://user-images.githubusercontent.com/47860561/130292392-f0ded6b8-938a-4d0e-b135-40157ffed5f5.png)

![](https://user-images.githubusercontent.com/47860561/130292431-def2469d-466c-4fae-a085-087569348412.png)

The image below shows the services application running with the Application Identity services selected:

![](https://user-images.githubusercontent.com/47860561/130292625-652add98-bb46-413d-b848-d0266dbabad9.png)

The following image shows an administrator cmd prompt with the command to set the Application Identity service to automatically start:

![](https://user-images.githubusercontent.com/47860561/130292902-5812aba3-8e1e-4d02-8b27-4e6509e14ce3.png)

Once the above steps have been taken, the AppLocker Properties can be changed to enforce the rules on the system as show in the screenshot below:

![](https://user-images.githubusercontent.com/47860561/130305915-b10ecb5e-a4aa-41d0-8deb-c4ffeea7951d.png)

The following setting can be changed after a system restart to allow users to access windows and use signed package applications: 

![](https://user-images.githubusercontent.com/47860561/130304460-d3842b6c-aeac-449d-8a60-023436d1dd7c.png)

With the below command I created a new user to test the new rules on:

![](https://user-images.githubusercontent.com/47860561/130304621-4c33246c-c766-4802-99f2-cbf639f3d8e8.png)

The below image shows the executable rule that I set with it's path where the users are allowed to download and run programs:

![](https://user-images.githubusercontent.com/47860561/130305691-2bfe1dfe-32da-4717-b141-c0c0af7af305.png)

## Hardships with the Assignment

Despite having the rules set and the system restarted my newuser was still able to install and run programs outside of the assigned path. Despite not being part of the Admin group my newuser was able to get around the security settings in place. There was also a noticeable lack of logs generated from the system.





