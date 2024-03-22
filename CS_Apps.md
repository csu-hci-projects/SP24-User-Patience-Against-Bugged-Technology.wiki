The CS Department allows for deployment of web applications through student accounts. Here is how to set it up: 
#### Step 1: SSH + VPN 
You first have to SSH or log into a CS computer. Make sure to use a CSU VPN. 
#### Step 2: Folders
In the files on your CS Account, there are two pre-made folders; public_html and local_html. Anything in these folders can be accessed on the web, given the proper permissions are enabled on the files. This project uses php and css files specifically. 
#### Step 3: Permissions
To make files viewable, you have to chmod the file and any folder that they are in. Use this command:   
`chmod 744 filename.php`  
#### Step 4: Access
You can then access the files at the following URLs:  
For public_html, use: 
`https://www.cs.colostate.edu/~eid/filename.php`  
For local_html, use: 
`https://www.cs.colostate.edu:4444/~eid/filename.php`