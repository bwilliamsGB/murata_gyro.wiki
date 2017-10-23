Open a terminal and install git, vim and allow for ssh access:

     open a terminal using cntl-alt-t
     sudo apt-get install vim git openssh-server

Pull down the git repository for pro-mini-murata:

     from a browser go to https://github.com/bwilliamsGB/murata_gyro
     click on 'clone or download' and click download zip
     from a terminal move the zip file to where you want it and simply unzip filename

Change to the correct branch:

     git checkout three_gyros_pro_mini

Install pip and ino (the arduino tool):

     sudo apt-get install python-setuptools python-dev build-essential 
     sudo easy_install pip
     sudo pip install ino

Connect a pro-mini arduino wired with the murata gyro sensor.
Build and upload the code using the ino commands:

     ino clean && ino build
     ino upload && ino serial
     
