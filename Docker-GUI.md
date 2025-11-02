
# Welcome to the GUI Wiki

This install is for those who want to have the GUI for UA present on their system.
-
**Standard Installation**

1. Read some docker instructions if needed https://github.com/Audionut/Upload-Assistant/wiki/Docker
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
2. Update the docker-compose.yml file for desired ports.
3. Update the docker-compose.yml for your desired mounting paths.

Click Save Changes.

If you want an icon-accessible web link, edit the stack ui labels and point it to:

    http://[IP]:yourport
<img width="600" height="458" alt="2" src="https://github.com/user-attachments/assets/86e602f4-9ec7-4697-b788-fc57d889ed81" /> 

Click OK and Compose Up.

Once built — enjoy!