## Setup and installation:

1. To execute this project, python3 interpreter, Pycharm IDE (PyCharm 2017.2.2 (Build #PY-172.3757.67)) are required.

## Download the necessary files from the below links: 

* [Python v3.6.2](https://www.python.org/downloads/)

* [Pycharm community IDE](https://www.jetbrains.com/pycharm/download/#section=windows)

Install python3 and Pycharm IDE. After installation, open select interpreter as python3 in Run/Debug configuration as shown below.

![alt text](https://github.com/sudheerExperiments/Advising-simulation-RPC-and-Message-Queuing/blob/master/Images/Image1.jpg)


## Project execution:

1. MessageQueuingServer
2. StudentProcess
3. AdvisorProcess
4. NotificationProcess

*The project consists of message queue backup file, `MessageQueueBackup.txt`, which is used by the program to backup and restore message queue.*

1. Run *MessageQueuingServer* using the below command.

`python MessageQueuingServer.py`

After executing, the process will wait for messages from other processes and will run in an infinite loop as shown below.

![alt text](https://github.com/sudheerExperiments/Advising-simulation-RPC-and-Message-Queuing/blob/master/Images/Image2.jpg)

2. Run *StudentProcess* using the below command.

`python StudentProcess.py`

After executing, the process runs in an infinite loop and asks user for input as shown below.

![alt text](https://github.com/sudheerExperiments/Advising-simulation-RPC-and-Message-Queuing/blob/master/Images/Image3.jpg)

```
Sample input:

Enter your name: <name>
Enter subject to request clearance: <subject code>
```

Server receives a request and displays current message queue as shown below.

![alt text](https://github.com/sudheerExperiments/Advising-simulation-RPC-and-Message-Queuing/blob/master/Images/Image4.jpg)

If the message is received by server, a status message, **Message received** will be displayed. Then the program will prompt user to display his next input.

3. Run *AdvisorProcess* using the below command.

`python AdvisorProcess.py`

After executing, the process runs in an infinite loop. If there are any messages from StudentProcess, it receives those and displays random decisions or displays status message and sleeps for three seconds and queries server again. This is shown as below.

![alt text](https://github.com/sudheerExperiments/Advising-simulation-RPC-and-Message-Queuing/blob/master/Images/Image5.jpg)

Server receives decision from advisor process and displays current message queue as shown below.

![alt text](https://github.com/sudheerExperiments/Advising-simulation-RPC-and-Message-Queuing/blob/master/Images/Image6.jpg)

If the server crashed before delivering messages it is displayed in the queue and gets delivered on current request.

1. Run *NotificationProcess* using the below command.

`python NotificationProcess.py`

After executing, the process runs in an infinite loop and requests server for advisor responses. If any new messages are present, the process displays results or sleeps for seven seconds and queries server again. When there are no new messages to display, a message is displayed. This is shown below.

![alt text](https://github.com/sudheerExperiments/Advising-simulation-RPC-and-Message-Queuing/blob/master/Images/Image7.jpg)

The messages will be delivered one by one to NotificationProcess. The status of the queue is displayed in server process. Once all messages are delivered to notification process, the server displays empty queue as shown below.

>127.0.0.1 - - [05/Nov/2017 14:26:08] "POST /RPC2 HTTP/1.1" 200

The above RPC2 HTTP message is displayed when NotificationProcess queries server for any new messages. This message is displayed for every new call from NotificationProcess.

![alt text](https://github.com/sudheerExperiments/Advising-simulation-RPC-and-Message-Queuing/blob/master/Images/Image8.jpg)

## Using backup:

### Part 1:

To test the backup process, follow the below steps.

1. Run *MessageQueuingServer*
2. Run *StudentProcess* and enter details.
3. Do not run **AdvisorProcess** or **NotificationProcess**
4. Terminate *MesssasgeQueingServer* by pressing `Ctrl + c`.

The process is shown as below.

![alt text](https://github.com/sudheerExperiments/Advising-simulation-RPC-and-Message-Queuing/blob/master/Images/Image9.jpg)

The MesssasgeQueingServer will take backup to MesssasgeQueingServer.txt as shown below.

![alt text](https://github.com/sudheerExperiments/Advising-simulation-RPC-and-Message-Queuing/blob/master/Images/Image10.jpg)

### Part 2:

1. Run *MessageQueuingSever*
2. Run **AdvisorProcess** and **NotificationProcess**.
3. Do not run *StudentProcess*.
4. Terminate *AdvisorProcess*, *NotificationProcess*, *MessageQueuingSever*.

Messages from previous run will be delivered to processes as shown below.

**AdvisorProcess and NotificationProcess:**

![alt text](https://github.com/sudheerExperiments/Advising-simulation-RPC-and-Message-Queuing/blob/master/Images/Image11.jpg)

### MessageQueuingServer:

![alt text](https://github.com/sudheerExperiments/Advising-simulation-RPC-and-Message-Queuing/blob/master/Images/Image12.jpg)

Check *MessageQueuingSever.txt* Messages from previous run will be cleared from file as shown below.

![alt text](https://github.com/sudheerExperiments/Advising-simulation-RPC-and-Message-Queuing/blob/master/Images/Image13.jpg)

## References:

* [Server](https://docs.python.org/3/library/xmlrpc.server.html#module-xmlrpc.server)
* [Client](https://docs.python.org/3/library/xmlrpc.client.html#module-xmlrpc.client)
* [Dynamic functions](https://stackoverflow.com/questions/494997/howto-xml-rpc-dynamic-function-registration-in-python)
* [Keyboard Interrupt](https://stackoverflow.com/questions/21120947/catching-keyboardinterrupt-in-python-during-program-shutdown)
* [Infinite loop](https://codedump.io/share/4wmAPzixsCJz/1/how-to-run-the-python-program-forever)
* [Threading](https://www.tutorialspoint.com/python/python_multithreading.htm)
* [Networked chat](https://youtu.be/PkfwX6RjRaI)