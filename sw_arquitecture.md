# Sofware Arquitecture
For the APP we need to support, recieve and process a high number of request, for that we use different strategies like cache or a load balancer, also we must have multiples API instances to process all the requests.

In this Software we use Nginx to balance load of the different API instances deployed in a Puma web server and caching, supporting high avaliability.

For the notifications, Firebase Cloud Messaging is used no send push notifications to all the devices that is needed.

![Arquitecture](images/Arquitecture-Diagram.png)