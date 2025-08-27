1. Visit the official Apache JMeter website and download the latest version of JMeter as a zip file.
2. Extract the contents of the downloaded zip file to a desired location on your computer.
3. Open the terminal and navigate to the /bin folder within the extracted JMeter directory.
4. Execute the command sh jmeter.sh to launch Apache JMeter with its graphical user interface (GUI).
5. ![img.png](img.png)
6. ![img_1.png](img_1.png)
7. ![img_2.png](img_2.png)
   - Number of Threads (users)
   The number of virtual users or threads that will be simulated during a load test. For example, if we set the Number of Threads to 100, JMeter will simulate 100 concurrent users executing the test steps concurrently.
   - Ramp-up period (second)
   Time is taken to gradually increase the number of virtual users or threads to reach the desired concurrency level during a load test.
   Small Example: We have a Thread Group with a total of 100 threads and a Ramp-Up Period of 10 seconds. During the first second, JMeter may start with 10 threads, adding an additional 10 threads each second until it reaches the maximum of 100 threads by the 10th second.
   - Loop Count
   The number of times a Thread Group will be executed during a load test.
8. Right-click on the Thread Group and then Add -> Sampler -> HTTP request
   ![img_3.png](img_3.png)
Configure the HTTP Request element with the relevant values for Protocol, Server Name, and Port Number as shown below:
![img_4.png](img_4.png)
9. Adding Listeners
![img_5.png](img_5.png)
10. ![img_7.png](img_7.png)
11. ![img_6.png](img_6.png)

