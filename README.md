# AWS Cloud Residency Curriculum README #

### What is this repository for? ###

This repository contains the digital course content curriculum for Slalom's AWS Cloud Residency program.  
Version 1.0.0  
Last Updated: 07/20/2022  

### How do I get set up? ###

1. Clone this repository to your local machine. To clone via SSH, you will need to setup an SSH key in your Bitbucket Personal Settings. To do this, follow the instructions outlined [here](https://support.atlassian.com/bitbucket-cloud/docs/set-up-an-ssh-key/).
2. The course content for each sprint is located in its own directory. To view a sprint's content, change directory to the sprints designated folder.
3. To view the course content, spin up a server on your local machine. This can be done using Python's HTTP server.  
Follow the instructions below:
    * Check that Python is installed on your local machine by executing the following commands. The correct command will depend on the Python version installed on your local machine.   
       `python --version`  
       `python3 --version`  
       *If Python is not installed on your computer, download Python onto your local machine.*
	   
    * When in the desired sprints folder, run the following command to spin up a server on your local machine.  
       `python -m http.server`  
       `python3 -m http.server`  
	   
    * Once the command executes successfully, open up a browser such as Google Chrome and navigate to localhost:8000 to view the sprint course content.



### Respository Contact ###

If you have any questions or concerns regarding this repository and its contents, please reach out to Lili Bourgeois (lili.bourgeois@slalom.com)