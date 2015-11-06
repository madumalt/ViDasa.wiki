# Introduction #
## overview ##
**ViDasa** is a software system that will basically detect the pedestrians waiting to cross the road and analyze the traffic flow and the types of vehicles and come-up with optimum traffic light signals to be sent to the traffic light controller. This  will  happen  continuously  on  real-time  ensuring  the  efficient  and  adaptive  traffic  and pedestrian controlling.
## requirement specification ##
One  360-CCTV  camera  with  a  fish-eye  lens  will  be  mounted  at  the  pedestrian  crossing  as required and the decoded video footages coming from the CCTV camera will be analyzed and the following information will be extracted on real-time.
* No of Pedestrians waiting to cross the road on both sides and pedestrian movements on the crossing.
* Vehicle movements in terms of average speed of arrival and the types of vehicles (i.e. motorcycle, large vehicles, small vehicles etc.)
* Vehicles and pedestrians violating the red light condition & other traffic rules such as overtaking on pedestrian crossing.(optional)

Then based on the observed parameters a small AI which is specifically designed to generate controlling signals will generate controlling signals to be sent the traffic light controller. In the meantime statistical data will be sent to a central server for further use and for persisting them. Identified vehicles' details violating the red-light condition & overtaking on pedestrian crossing will also be sent to the central system with the timestamps.

When the green-light is on for the traffic and red-light for the pedestrians the software system will analyze the number of pedestrians waiting to cross the road, the traffic flow, and the types of vehicles in the traffic flow and make decisions based on  those parameters. While the red-light is on for traffic and green-light is on for pedestrians the system will analyze the pedestrian movements on the crossing and take decisions based on those parameters. In both cases the system will simultaneously analyze the video footage for vehicles and pedestrians violating the red-light conditions. Additionally it will check for overtaking of vehicles on the crossing.

## Related Publications ##
[Blog Post, Introducing ViDasa](http://madumalt.blogspot.com/2015/11/vidasa-vision-based-pedestrian-crossing.html)