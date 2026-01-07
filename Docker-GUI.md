
# Welcome to the GUI Wiki

This install is for those who want to have the GUI for UA present on their system.
-
**Standard Installation**

1. Read some docker instructions if needed https://github.com/Audionut/Upload-Assistant/wiki/Docker
1a. Read some notes on the webui https://github.com/Audionut/Upload-Assistant/blob/master/docs/web-ui.md
2. Create your Upload-Assistant folder with /data/* sub folder for the config.py. 
3. Copy `config.py` into your Upload-Assistant/data/* folder.
4. Download the [docker-compose.yml](https://github.com/Audionut/Upload-Assistant/blob/master/docker-compose.yml) from GitHub. Drop into your Upload-Assistant folder.
5. Update the docker-compose.yml file for desired ports.
6. Update the docker-compose.yml for your desired mounting paths.

In terminal, navigate to the directory:

    cd /path/.../Upload-Assistant/

Then run:

    docker compose up

Enjoy!
-

## Unraid Installation

Make sure you have the Compose plugin installed:
https://forums.unraid.net/topic/38582-plug-in-community-applications

Add New Stack — Name: Upload-Assistant

Click Advanced — set the appdata path to:

    /mnt/user/appdata/Upload-Assistant/
<img width="600" height="458" alt="1" src="https://github.com/user-attachments/assets/7cc248ca-645b-4215-a4da-e906f9941638" />

Click OK.

Click the Gear Icon next to the stack name → Edit Stack → Compose File.

1. Copy the [docker-compose.yml](https://github.com/Audionut/Upload-Assistant/blob/master/docker-compose.yml) file from the GitHub repo into the compose editor.
<img width=1130 height=170 alt="2" src="https://github.com/user-attachments/assets/fa31ed99-7fd3-4277-893f-3349f3475ca0"/> 
3. Update the docker-compose.yml file for desired ports.
4. Update the docker-compose.yml for your desired mounting paths.

Click Save Changes.

If you want an icon-accessible web link, edit the stack ui labels and point it to:

    http://[IP]:yourport
<img width="600" height="458" alt="2" src="https://github.com/user-attachments/assets/a407956c-57f7-486c-adf1-0691f105f143"/> 

Click OK and Compose Up.

Once built — enjoy!


So, How do I use this? 
-
**GUI Walkthrough**

After starting the container, you can access it by the default http://localhost:5000 or on unraid, you can click the circle and select webUI [note this is only available for those who have set a Stack UI Label above]

<img width="204" height="300" alt="Screenshot-2025-11-02-082849" src="https://github.com/user-attachments/assets/12c220d0-71f1-4651-a9bd-1015892bfecb" />

Once you load up the GUI front end, you will see your /path/to/files on the left side of the screen. This is your file browser. The files will be pathed under /data/*. Here you can path direct to your files and videos. 

If you would like a light theme, please use the toggle up at the top right corner. 

You can select both single files and folders. Here, I have selected a single file and I have also added additional args for the -tmdb. Here you can put in your addition arg's for whatever you need. 
<img width="1000" height="540" alt="Screenshot-2025-11-02-084517" src="https://github.com/user-attachments/assets/7a174422-f20c-4828-bff1-f7554cac95a9" />

Once you hit "Execute Upload" you will start to see the terminal write. 
*NOTE: if at any time, the text cuts off. Please just zoom out your screen.*
<img width="1000" height="584" alt="Screenshot-2025-11-02-084538" src="https://github.com/user-attachments/assets/3e39ea9d-81ce-49ef-b32c-8296e3b4573c" />

If you want to cancel the upload, hit the "Kill & Clear" in red - beside the grey executing bar. This will kill the process and clear the terminal screen. 