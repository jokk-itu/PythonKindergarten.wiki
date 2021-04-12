# Week 9
1. **What was the biggest task the group solved during the last week?**
* Re-enabled logging (after adding Index Lifetime Policy)
* Moved to new servers and DigitalOcean account (due to trial issues)
* Worked on implementing Codecoverage in Sonarcloud and enhance testing 
   
2. **What is the biggest road block that the group has to sort out as soon as possible to proceed with work?**
* Nothing in particular, just need more time + the simulator not working

3. **With the other groups, we would like to share the following:**
* Nothing in particular

***

# Week 8
1. **What was the biggest task the group solved during the last week?**
* Implementation of logging in our C# project (using Serilog) and setup of ELK stack. (had to upgrade droplet due to ES mem consumption). Asynchronously pushing logs directly to ES from Serilog
* Implementation of basic direct messages using RabbitMQ and MQTT over WS. No message persistence, but supports private and group chats (not implemented in frontend yet)
* Implementation of user search bar.
   
2. **What is the biggest road block that the group has to sort out as soon as possible to proceed with work?**
   No big road blocks, but we would like to setup nginx to avoid different ips and ports for monitoring, logging, database etc.
   Figure out how to do log rotation

3. **With the other groups, we would like to share the following:**

   How did others handle log rotation?
   How did you approach installing ES? Seems very memory hungry and was not possible to basic droplet.