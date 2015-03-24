To use in a "live" environment, follow the instructions found in the (Install)[Install] page, and then launch Kodi.

First, go to *System > Add-Ons > Disabled Add-Ons > PVR IPTV Simple Client* and select "Configure."

![](KodiPVRConfig-All.png)

Under the *General* tab, set location to "Remote Path" and M3U Play List URL to "http://localhost:8000/iptv/channels.m3u8"

![](KodiPVRConfigHTTPChannels.png)

**TODO** - EPG Configuration

**TODO** - Screen Shot

Visit the "Channel Logos" tab, selecting "Remote Path" for location and then use "http://localhost:8000/media/logo/channel/" for the Channel Logos Base URL.

![](KodiPVRConfigHTTPLogos.png)

Press "OK", and then press "Enable" to turn on the plug-in.

Next, go to *Settings > Live TV > General* and turn on Live TV (check the "Enabled" button). Everything else should stay as it is. Escape out of the menu, and the "Live TV" menu should appear on your home screen. You should now be able to navigation to and watch your live streams.

![](KodiChannels.png)

Note that for this to work, you will need to have this app running whenever you have KODI up.
