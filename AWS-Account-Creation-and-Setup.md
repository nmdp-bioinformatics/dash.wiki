##Signing up for your AWS account

_**Important: You will need a credit card if you choose to create an AWS account. It is your responsibility to close the account after use to avoid any additional charges.**_

_Note: Part of the sign-up procedure involves receiving a phone call and entering a PIN using the phone keypad._

1. Go to http://aws.amazon.com, and then click Sign Up.
2. Follow the on-screen instructions.
3. Additional information on getting started with AWS can be found at http://aws.amazon.com/getting-started/


## Creating your AWS Key Pair
1. Open the Amazon EC2 console.
2. From the navigation bar, select **US East (N. Virginia)** Region for the key pair.
3. Click **Key Pairs** in the navigation pane.
4. Enter a name for the new key pair in the Key pair name field of the **Create Key Pair** dialog box, click **Create**.
5. The private key file is automatically downloaded by your browser. The base file name is the name you specified as the name of your key pair, and the file name extension is .pem. Save the private key file in a safe place. (ie. ~/.ssh/my-key-pair.pem)

**Mac and Linux**

* If you are on a Mac or Linux system and do not have a .ssh directory, run the command below from a terminal.

``mkdir ~/.ssh/``

* Move your private key to the .ssh directory.

``mv ~/Downloads/<my-key-pair.pem> ~/.ssh``

* Set the correct permissions.

``chmod 400 ~/.ssh/<my-key-pair.pem>``

**Windows**

* If you are on a Windows system, please follow the instructions on converting your .pem key to a .ppk [using PuTTygen](https://github.com/nmdp-bioinformatics/dash/wiki/Shared-Hackathon-Server-Access)


## Launch Instance from Amazon Machine Image (AMI)
1. From the AWS console navigate to **Services --> EC2** and click on **Launch Instance**
2. You should now be in the **Choose AMI** menu. Click on **Community AMIs** and search for **ami-45f6d375** (in US oregon region) or **ami-45f6d375** (in us East region) click **Select** 
3. Select a size for the instance. Click **Configure Instance Details** (It is recommend that you use an m3.large, you may select a smaller size but it may take longer to run the pipeline.  Some tools, such as bwa.kit, behave poorly when given insufficient RAM.  Our testing indicates that an m3.large should provide enough memory to let all the command line otols work.  Also note that anything smaller than an m3.medium will have to be launched into a VPC, which is a bit more of an advanced topic.)
4. Make sure that **Network** is set to **EC2 Classic**. Click **Add Storage**
5. Under **Size (GiB)** ensure **150GB** are allocated to the Root drive. Click **Tag Instance**
6. You may enter a name for your new instance in the **Value** field. Click **Configure Security Group**
7. You can leave the default configurations. Click **Review Instance Launch**
8. Ensure all settings are correct and click **Launch**
9. You will be prompted to select a **Key Pair**. Select **Choose an existing key pair** and select the key pair you generated earlier from the drop down list. Check the **acknowledgement** box and click **Launch Instance**
10. It should take about a minute to launch the new instance. You can check the status of the instance by going to **Services --> EC2 --> Instances**
11. When the instance finishes launching you may ssh to it from a terminal window on Mac or Linux by running the command below:

``ssh -i <path-to-private-key> ubuntu@<your-public-ip-address>``

If you are using a Windows system, please follow the instructions found [here](https://github.com/nmdp-bioinformatics/dash/wiki/Shared-Hackathon-Server-Access)