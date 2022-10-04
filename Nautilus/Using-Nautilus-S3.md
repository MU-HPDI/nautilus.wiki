Previous tutorials have shown how to use personal cloud services to stage data on PVC on the Nautilus cluster. However, there is also an option to use S3 cloud storage provided by Nautilus. 

These resources can be used for uploading datasets to Nautilus PVC, downloading results and artifacts from pods and jobs to other systems and/or your local machine, or for moving data between Kubernetes namespaces.

## Requesting Access to S3 Resources

#### 1. Create account
In order to gain access to the S3 resources, you will need to request an S3 access key and secret. To do this you need to create an account in their _[matrix]_ server [here](https://element.nrp-nautilus.io/#/welcome).

#### 2. Send access request message
Once you have created an account and verified your email address, you can send a message in the **Nautilus Support** channel (seen on the left sidebar) requesting access to the S3 resources. You will also need to specify which regional pool works best for you. 

Here is a sample message:
>Hi. I was hoping to request access to the S3 resources. The central pool would work best for me. Thank you! 

#### 3. Check your Private Messages
Once an admin sees your request for access to S3 resources, they will send you a private message asking for your email. After you provide an email address (it is recommended to use the same email address you use for the PRP Portal), you will be sent an access ID and secret access key. These two strings will enable you to create and interact with S3 buckets provided by Nautilus


## Uploading Data to S3

## Downloading Data from S3

## Transferring Data between Namespaces