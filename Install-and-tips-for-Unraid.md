CREDITS: To the author/s at Aither.

## How to install L4G natively on Unraid

 Disclaimer: This guide comes as is, and i do not claim to be someone who knows how to fix things if you break it

As unraid is completely focused on docker, i was having issues installing L4g to work on unraid, i also didn't find using the docker image to be easy.

So here are the steps you will need to take to get l4g to work directly on unraid.
```
1. You will need the nerd tools package, this can be installed from CA app. 
After that enable this packages Spoiler
```

*Not sure which ones are absolutely essential but i got it working with the ones shown in screenshot, you can probably check by uninstalling some and see if it still works.
```
2. open a terminal on unraid, cd to the directory you want to install L4g or make a directory.
"git clone https://github.com/Audionut/Upload-Assistant.git" run the command,
the other stuff is standard steps you have to follow as per audionuts guide that can be found
here https://github.com/Audionut/Upload-Assistant
```
```
3. you will need some missing packages that are not included with nerdtools.

First is grabbing libffi and the steps you have to follow are here
https://forums.unraid.net/topic/129200-plug-in-nerdtools/page/7/#comment-1192737
```
```
4. Youre almost there, the final thing you need is ffmpeg and the steps to install are
as follows make a directory you want to download ffmpeg to then 
"wget https://johnvansickle.com/ffmpeg/builds/ffmpeg-git-amd64-static.tar.xz" this
will download the tar.xz file to the location you are in currently.
```

Next, unpack this, with "tar -xf ffmpeg-git-amd64-static.tar.xz"

this unpackes ffmpeg folder for you. Now cd to the newly unpacked folder, and run "cp -r ffmpeg /usr/bin" and "cp -r ffprobe /usr/bin" this add ffmpeg and ffprobe to be called anywhere.

you now are done, and l4g should work natively.

Thank you to noraa for all your help, shoutout to deeznuts and ringbear 

## Since people were asking how to do it in Unraid when still wanting CLI options, here goes:
    * create /mnt/user/appdata/l4g-upload-assistant
    * cd into folder, nano run-cli.sh, paste contents
    * adjust contents to match your setup
    * Ctrl+X to save
    * do chmod +x run-cli.sh
    * place config.py in here

```
#!/bin/sh
docker rm l4g-upload-assistant-cli

docker run \
  -d \
  --name='l4g-upload-assistant-cli' \
  --network=htpc \
  --entrypoint tail \
  -v '/mnt/user/share_media':'/data':'rw' \
  -v '/mnt/user/appdata/l4g-upload-assistant/config.py':'/Upload-Assistant/data/config.py':'rw' \
  -v '/mnt/user/appdata/qbittorrent/qBittorrent/BT_backup/':'/BT_backup':'rw' \
  -v '/mnt/user/appdata/l4g-upload-assistant/tmp':'/Upload-Assistant/tmp':'rw' 'ghcr.io/audionut/upload-assistant:master' \
  -f /dev/null

docker exec -it l4g-upload-assistant-cli /bin/sh
## After this, you can python3 upload.py --help
## To stop, type exit
## The container will continue to run
```

DO:
```
./run-cli.sh
```