# CodeAlpha - Jenkins Remoting

## Project Description

This project demonstrates how to configure Jenkins Master-Agent (Controller-Agent) architecture and execute remote jobs successfully.

## Technologies Used

* Jenkins
* Java
* Windows

## Steps Performed

* Installed Jenkins on Windows.
* Completed the initial Jenkins setup.
* Created an Agent node named **Agent1**.
* Connected the Agent to the Jenkins Controller using WebSocket.
* Created a Freestyle Project named **RemoteJob**.
* Configured the job to run on **Agent1**.
* Executed the remote build successfully.

## Output

```
Hello CodeAlpha
Jenkins Remoting Successful
Finished: SUCCESS
```

## Result

The Jenkins Agent was connected successfully, and the remote job executed with **Build Status: SUCCESS**.
