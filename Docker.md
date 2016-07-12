# Use Docker to see got in action

There is a Dockerfile which loads 
ruby 2.3, installs databases, copy the got project etc etc.

You have to change the Dockerfile in order to set 
password and secret keys.

    # git clone https://github.com/donapieppo/got.git
    # cd got
    # vi Dockerfile # in order to set secret keys
    # docker build -t got .

To open a shell and start the server

    # docker run -i -t got /bin/bash


    
