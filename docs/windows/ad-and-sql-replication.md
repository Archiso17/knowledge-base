# AD And SQL REplication

Setting Up AD
- From Add roles and features 
- Following these video AD was configured and Users where created

https://www.bing.com/videos/riverview/relatedvideo?q=how+to+configure+AD+in+windows+server&qpvt=how+to+configure+AD+in+windows+server&view=riverview&mmscn=mtsc&mid=7A150FFF0E6FE22972957A150FFF0E6FE2297295&&aps=128&FORM=VMSOVR

https://www.bing.com/videos/riverview/relatedvideo?&q=how+to+join+windows+server+instance+with+AD+user&&mid=518ADCB3287097FBCD54518ADCB3287097FBCD54&&FORM=VRDGAR

- Created user was provided with following credentials

- Administrator (Local)
- Domain Admins
- Domain Users
- Enterprise Admins
- Group Policy Creator Owners
- Remote Desktop Users
- Schema Admins

Database replication 

Using PUll subscription option

- Two windows server step up
- One server is setup for AD/DC, and a user is created with ... credential
- second instance is joined in AD and login with newly created users
- in both vms sql server and ssms version 20 were install for replication
- both sql server were logged in from ssms using windows creadential. Note:  After creating the user in AD, both vms were logged into from same users.

- then in Primary domain controller server, a floder was created and was shared into the network

- while configuring the distribution, that shared folder path was kept and configured the distribution

- a database was created and data was insert ,then publisher was configured in PDC, and for snapshot agent account login (test\pradhanadmin)(domain\account or user@example.com) same account that was logged in into vm was used

- then in second instance subscription was configured, when first instance publisher was used , (run each agent as its subscriber) pull subscription was used.

- for connection to distributor ((test\pradhanadmin)) same ad user was used from which both vms where logged into

- then futher configuration steps where done

- then the tables wheres replicated
