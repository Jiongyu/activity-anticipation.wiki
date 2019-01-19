# Home
Welcome to the GDUT Biomimetics and Intelligent Robotics Lab (BIRLs) repository, activity-anticipation wiki!
Our code currently uses ROS kinectic and Ubuntu 16.04. Please take a look at all of our demos.
To use this repo, please follow the following Installation Instructions.

# Overview

*  [Summary](https://github.com/Jiongyu/activity-anticipation/wiki#summary)
*  [Dependence](https://github.com/Jiongyu/activity-anticipation/wiki#dependence)
*  [Video](https://github.com/Jiongyu/activity-anticipation/wiki#video)
*  [Quickstart](https://github.com/Jiongyu/activity-anticipation/wiki#Quickstart)
*  [FAQ](https://github.com/Jiongyu/activity-anticipation/wiki#faq)

# Summary
This ros package is to show the SRNN prediction about some human activity useing the CAD120 dataset. 

If you want to get more information ,please access : 
> http://pr.cs.cornell.edu/humanactivities/.

# Dependence
ubuntu = 16.04

Ros = kinetic

theano = 0.9

numpy = 1.9.3 

matplotlib = 2.0.2

nose = 1.1.2

# Video 
You can access this website to get video:

Youtube: https://www.youtube.com/channel/UCVpZP1oKUq2jH4agHBC0oMQ

Youku: https://i.youku.com/i/UNTYyMTc4ODU5Mg==/videos?spm=a2hzp.8244740.0.0

# Quickstart
Beofore you run this node, please make sure your computer have been download theCAD120 dateset you can get from this webist http://pr.cs.cornell.edu/humanactivities/ and put it in the _**.src/activity-anticipation/src/**_ .

## ROS init:

    mkdir -p SRNN/src && cd SRNN/src/
    git clone https://github.com/Jiongyu/activity-anticipation
    cd ..
    catkin_make
    source devel/setup.bash


## code start:

Firstly,you should to run the  **readData.py**  to generate train,test,groud truth file.

`rosrun activity-anticipation readData.py`

Secondly, you should to run the **activity-rnn-full-model.py** to train model and it will genearte checkpoints file.

`rosrun activity-anticipation activity-rnn-full-model.py`

Thirdly,you should to run the **activity_prediction_sharedrnn.py** to generate the prediction file.

`rosrun activity-anticipation activity_prediction_sharedrnn.py`

Finally,you should to run the **having_meal.py and RVIZ** to show the consquence about detection and anticipation.

`rosrun activity-anticipation having_meal.py`

All right , you will see the consquence in the RVIZ.

# FAQ

1. how to you get the mean of the pik file about ground truth,test,train,prediction?

https://github.com/Jiongyu/activity-anticipation/blob/master/src/activity-anticipation/scripts/README.rst








