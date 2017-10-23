Open a terminal and install git, vim and allow for ssh access:

     open a terminal using cntl-alt-t
     sudo apt-get install vim git openssh-server
     sudo pip install ino

Pull down the git repository for pro-mini-murata:

     git clone git@github.com:bwilliamsGB/murata_gyro.git

Change to the correct branch:

     git checkout three_gyros_pro_mini

Install pip:

     sudo apt-get install python-setuptools python-dev build-essential 
     sudo easy_install pip

Connect a pro-mini arduino wired with the murata gyro sensor.
Build and upload the code using the ino commands:

     ino clean && ino build
     ino upload && ino serial
     
