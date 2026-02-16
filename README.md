<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Creating a Private Subnet

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-networks-private)

**Author:** asif naeem  
**Email:** asifnaim0123@gmail.com

---

## Creating a Private Subnet

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-networks-private_afe1fdbd)

---

## Introducing Today's Project!

### What is Amazon VPC?

Amazon VPC is virtually a private section or area in amazon cloud. It is useful because it is actually a logical isolation of all the resources inside a VPC, which separates from other resources from the cloud. This gives security and complete ownership of the resources inside a VPC.

### How I used Amazon VPC in this project

In today's project, I used Amazon VPC to create a private subnet, private network ACL, private route table for the newly created private subnet.

### One thing I didn't expect in this project was...

One thing I didn't expect in this project is would be easy to follow all the instructions.

### This project took me...

This project took me around one hour.

---

## Private vs Public Subnets

The difference between public and private subnets is that private subnet is not accessible from public internet wheras the public subnet is publicly accessible from internet.

Having private subnets are useful because some times we want to keep some resources like database, user login and some other important secured resources keep in private for security reason. Public exposure to internet for this resources increase threat of loosing or exposing private and confidentail info or resources.

My private and public subnets cannot have the same IP range as this might lead to ambiguity in allocating same ip to multiple resources under two different subnets.

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-networks-private_afe1fdbd)

---

## A dedicated route table

By default, my private subnet is associated with VPC's default route table which have access to internet gateway, so it has public internet access.

I had to set up a new route table because I want to restrict public internet access to the resources under my private subnet.

My private subnet's dedicated route table only has one inbound and one outbound rule that allows only local traffic.

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-networks-private_b4b904b5)

---

## A new network ACL

By default, my private subnet is associated with our VPC's deefault network ACL. And VPC's default network ACL allows all traffic which exposes our private subnet to unrestricted access from internet or pther untrusted networks. That's why we need to set up an new network ACL that restricts traffic and protects our private subnet.

I set up a dedicated network ACL for my private subnet because I want to restrict public access to my private subnet and only allow custom access to it. By default any custorm network ACL denies all traffic both in/out bound.

My new network ACL has two simple rules - deny all traffic both for inbound and outbound.

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-networks-private_1ed2cb07)

---

---
