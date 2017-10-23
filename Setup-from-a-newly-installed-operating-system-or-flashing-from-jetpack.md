Open a terminal and install git, vim and allow for ssh access:

     open a terminal using cntl-alt-t
     sudo apt-get install vim git openssh-server

Pull down the git repository for pro-mini-murata:

     from a browser go to https://github.com/bwilliamsGB/murata_gyro
     on git hub click on the three_gyros_pro_mini branch
     click on 'clone or download' and click download zip
     from a terminal move the zip file to where you want it and simply unzip filename

Install pip and ino (the arduino tool):

     sudo apt-get install python-setuptools python-dev build-essential 
     sudo easy_install pip
     sudo pip install ino

Install Arduino:

     sudo gedit /etc/apt/sources.list
     add this to the top:  deb http://ftp.de.debian.org/debian sid main 
     sudo apt-get update
     sudo apt-get install arduino

Connect a pro-mini arduino wired with the murata gyro sensor.
Build and upload the code using the ino commands:

     ino clean && ino build
     ino upload && ino serial
     
