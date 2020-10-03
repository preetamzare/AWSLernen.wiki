The part 01 of VPC is here
[Part01](https://github.com/preetamzare/AWSLernen/wiki/VPC-101)

*  A subnet can only have one route table associated at a time. This is the important things to remember. By default every subnet has main route table attached. You can create a new route table but the default routes will always be there.
* But route table can have many subnet associated
* VPC is always private. You must attached Internet Gateway to the VPC to make it public.
* Only one IGW can be attached to the VPC.

**When using Network ACLs, you must add an outbound rule for the response traffic as well as the inbound rule. Because Network ACL are stateless.**

### Security groups
The easiest way to understand SG is "These are firewall configure on the NICS". You can only add allow rule. There is no deny rule here. 