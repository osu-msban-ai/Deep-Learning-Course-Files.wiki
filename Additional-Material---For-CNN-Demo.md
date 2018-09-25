Make sure you select the right AMI for your p2.xlarge instance.

To search for the AMI, type "Deep Learning AMI (Ubuntu)"

1. Select the non-base version 
2. Follow the same steps that you would for launching an instance (Refer to T2 instance instructions [here](https://github.com/osu-msban-ai/Deep-Learning-Course-Files/wiki/Setup-AWS-Instances#getting-a-t2-instance-running))
3. Make sure you create a new key-pair


After you are launching your p2 instance through putty make sure you do the following:
1) Create the folders nbs and data in this order /home/ubuntu/nbs/data. DO NOT create the kaggle_dogscats folder. 
2) To install kaggle-cli that allows you to download the data:
After establishing putty connection, type "source activate tensorflow_p36" (without quotes)
Type "sudo pip3 install kaggle-cli"

Note: Type conda info --envs to see the list of environments, you should see tensorflow_p36 listed. p36 stands for python 3.6. Make sure you type "source activate tensorflow_p36" before you run your jupyter notebook or tensorboard commands. tensorflow_p36 should be your choice of Jupyter Notebook kernel as well. 


Now run the jupyter notebook normally, do not run the data augmentation code in the beginning.

Useful information:

Sign up for GitHub student developer pack. This will give you $150 in AWS Credits that you can use towards your AWS costs. (You can do this while you wait for P2 instance access)

You will also get a bunch of other stuff, including Heroku, a tool that can be used to build a cool website out of your predictive models.

