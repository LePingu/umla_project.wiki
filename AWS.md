# Creation of a DNS config

## AWS Route 53

Specify the domain name in AWS

![image](https://user-images.githubusercontent.com/12187096/57309475-13484780-70e0-11e9-913f-356a123418cb.png)

Copy two of the hosted zone NS

![image](https://user-images.githubusercontent.com/12187096/57309621-50acd500-70e0-11e9-9b9d-450ab429c13e.png)

## OVH Domain name

- It is possible Buy the name under OVH and then map the DNS server as follow. 
- Otherwise, buying the name under AWS Route 53 is possible as well

Go into the DNS Servers tab 

- Change the config
- Put the NS given from Amazon

![image](https://user-images.githubusercontent.com/12187096/57310378-9f0ea380-70e1-11e9-9b7b-8d80dcfc5547.png)

# AWS CLI 

- Install the Console application with pip (Pre-install python )
Create a bucket: `aws s3 mb s3://bucket_name.domaine_name`



