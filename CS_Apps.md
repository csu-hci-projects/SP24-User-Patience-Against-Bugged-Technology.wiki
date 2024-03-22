The CS Department allows for deployment of web applications through student accounts. Here is how to set it up: 
#### Step 1: SSH + VPN 
You first have to SSH or log into a CS computer. Make sure to use a CSU VPN. 
#### Step 2: Directories
In the files on your CS Account, there are two pre-made directories; `public_html` and `local_html`. Anything in these folders can be accessed on the web, given the proper permissions are enabled on the files. This project uses php and css files specifically. 
#### Step 3: Permissions
To make files viewable, you have to chmod the file and any folder that they are in. Use this command:     
`chmod 744 filename.php`    
For any directory, make sure you use this command:   
`chmod 711 directoryname`
#### Step 4: Access
You can then access the files at the following URLs:  
For `public_html`, use: 
`https://www.cs.colostate.edu/~eid/directoryname/filename.php`  
For `local_html`, use: 
`https://www.cs.colostate.edu:4444/~eid/directoryname/filename.php`
#### Extra Info
* The `public_html` folder can be viewed by anyone with an internet connection, while the `local_html` folder can only be viewed on CSU wifi. 
* _RI NOTE: Since I don't know how to link my CS account and Github, and I don't think I can, a manual release of any code updates would have to be uploaded onto my account for the website hosting the project to change. What this means is that **changes published to the main GitHub branch will not automatically update the release**. You can, however, see the changes you are making by opening the php file you are working on on a browser, via "File>Open With>"._
> * _You can also make your own release on your own CS account if you want to really test it out! Just make sure the permissions are correct- 711 for directories, and 744 for files_
* The current official release of this project is hosted at https://www.cs.colostate.edu/~ri1223/cs464/index.php