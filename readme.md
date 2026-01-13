Plan of this repository is to have an (AUR) arch package which provides a working systemd based
pipewire / wireplumber installation suitable for a headless system - so in "system mode". I had
this setup with pulseaudio, but I believe it's time to move on. Also pipewire has some features 
build-in I formerly had to provide manually (e.g. ROC send to watch TV on the big screen and
audio routed to my mobile where I have headphones connected).

In my setup I have currently Kodi, TVHeadend, and Librespot. Note that system mode is not necessary
for Kodi, and maybe there is also a way to get audio out of Librespot with the "normal" way of
running pipewire, but currently I'm already too deep into the rabbit hole to give up.

I first tried the solution discribed by @atetzner [in this gist](https://gist.github.com/atetzner/2417005bf80b890113ec105c1270bab6).
Without succcess, but you should know that there are working setups out there.

I found out that there are these debian packages, which sounded promising
(and on first impression a bit simpler):
 * https://packages.debian.org/sid/pipewire-system-services
 * https://packages.debian.org/sid/wireplumber-system-services
 
Sadly I do not find a documentation of these packages, so I started a debian (SID) container and
installed them for analysis.
This is the relevant part from the installation log:
```
Setting up pipewire:amd64 (1.4.9-1+b1) ...
Creating group 'pipewire' with GID 995.
Creating user 'pipewire' (system user for pipewire) with UID 995 and GID 995.
Created symlink '/etc/systemd/user/default.target.wants/filter-chain.service' → '/usr/lib/systemd/user/filter-chain.service'.
Created symlink '/etc/systemd/user/sockets.target.wants/pipewire.socket' → '/usr/lib/systemd/user/pipewire.socket'.
Created symlink '/etc/systemd/user/default.target.wants/pipewire.service' → '/usr/lib/systemd/user/pipewire.service'.
Setting up wireplumber (0.5.13-1) ...
Created symlink '/etc/systemd/user/pipewire-session-manager.service' → '/usr/lib/systemd/user/wireplumber.service'.
Created symlink '/etc/systemd/user/   pipewire.service.wants/wireplumber.service' → '/usr/lib/systemd/user/wireplumber.service'.
Setting up pipewire-pulse (1.4.9-1+b1) ...
Created symlink '/etc/systemd/user/default.target.wants/pipewire-pulse.service' → '/usr/lib/systemd/user/pipewire-pulse.service'.
Created symlink '/etc/systemd/user/sockets.target.wants/pipewire-pulse.socket' → '/usr/lib/systemd/user/pipewire-pulse.socket'.
Setting up wireplumber-system-services (0.5.13-1) ...
Setting up pipewire-system-services (1.4.9-1) ...
(cut)
```

So these packages just install some systemd system services / sockets and doesn't even enable them or
disable the systemd user services..

This is the user / group which has been created by the (non-system) pipewire-audio package:

```
# cat /etc/passwd | grep pipewire
pipewire:x:995:995:system user for pipewire:/nonexistent:/usr/sbin/nologin
# cat /etc/group | grep pipewire
pipewire:x:995:
```

This is the list of files of the pipewire-system-services package:
 * /usr/lib/systemd/system/pipewire-manager.socket
 * /usr/lib/systemd/system/pipewire-pulse.service
 * /usr/lib/systemd/system/pipewire-pulse.socket
 * /usr/lib/systemd/system/pipewire.service
 * /usr/lib/systemd/system/pipewire.socket

And this the list for wireplumber-system-services:
 * /usr/lib/systemd/system/wireplumber.service
 * /usr/lib/systemd/system/wireplumber@.service

I include the files here as a starting point.

Next step was to experiment on my test Pi (Raspberry Pi 3, aarch64, rpi kernel, fresh install).
I masked the pipepwire user services / sockets and enabled the new system services / sockets:
```
systemctl enable pipewire-manager.socket pipewire.service wireplumber.service  pipewire-pulse.service
systemctl --global mask pipewire-pulse.service pipewire-pulse.socket pipewire.socket
```
Then after a reboot the new services are running. But the journal still shows some errors 
and `aplay -l` and pw-ctl only show a null sink (but the Pi is only connected to 
ethernet, not HDMI, and the audio jack is not enabled, so that may be okay).

This is the current state, more to come...

Minor update: even with a HDMI device plugged there is no device visible to Pipewire or Pulseaudio. It's only listed in `aplay -l`.
