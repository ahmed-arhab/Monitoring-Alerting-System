### How i Used CloudWatch and SNS to create a Monitoring and Alerting System on AWS
# Overview

One of the most crucial duties of a cloud engineer i smonitoring. Perfomance, cost, failures, and scaling issues can all be seen with a well-designed monitoring system.
Using AWS CloudWatch, SNS, adn EC2, I created a straightforward but effective monitoring and alerting workflow for this project.

# Overview of Architecture
### My Configuration consists of:
  - An EC2 instance is a basic application server.
  - CloudWatch Metrices : network, CPU usage, and status checks
  - CloudWatch Alarm : keeps track of CPU usage
  - SNS Topic : notifies me via email 

Flow: CloudWatch Alarm --> SNS Email --> High CPU on EC2 --> An Engineer acts

The First Step I took was to launch an EC2 instance.
I set up an Amazon Linux 2 t2. micro instance.
To mimic load, I installed a little Python script:

```bash
sudo yum install stress -y
stress --cpu 2 --timeout 60
```
This helped me test the CloudWatch alarm.

### Creating a CloudWatch Alarm
In the CloudWatch console:
  - Metric: CPUUtilization
  - hreshold: > 70% for 2 minutes
  - Evaluation: 2 data points

### Setting Up SNS Notifications
  - I created an SNS topic called `ec2-alerts-topic`
  - I added my email as a subscriber and confirm it.

### Connecting the Alarm to SNS
I linked the alarm action --> "Send notification to SNS topic"

After running the CPU stress tool, I received an email: 
“ALARM: CPUUtilization exceeded 70% on instance i-xxxxxx.”

### What I learned 
  - How to observe EC2 metrices
  - Creating alert thresholds
  - Understanding false positives
  - using SNS as a notification layer
  - Basic of incident response as a cloud engineer

### Conclusion
This project gave me real hands-on experience with CloudWatch, which is essential for cloud Eng roles. I learned how small misconfigurations can cause noisy alerts, and how good monitoring design improves reliability.
This is the foundation for more advanced monitoring systems like CloudWatch Logs Insights and Distributed Tracing.
