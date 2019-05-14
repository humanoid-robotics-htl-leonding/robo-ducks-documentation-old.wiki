When starting tuhhnao on Judy the following error occurs:

```
roboducks16 [0] ~/naoqi/bin $ ./tuhhNao 
[TUHH_INFO	] Starting tuhhNao!
ALSA lib pcm_dmix.c:1035:(snd_pcm_dmix_open) The dmix plugin supports only playback stream
[TUHH_INFO	] Could not open PortAudio input device, will retry.
ALSA lib pcm_dmix.c:1035:(snd_pcm_dmix_open) The dmix plugin supports only playback stream
[TUHH_INFO	] Could not open PortAudio input device, will retry.
ALSA lib pcm_dmix.c:1035:(snd_pcm_dmix_open) The dmix plugin supports only playback stream
[TUHH_INFO	] Could not open PortAudio input device, will retry.
^CALSA lib pcm_dmix.c:1035:(snd_pcm_dmix_open) The dmix plugin supports only playback stream
[TUHH_INFO	] Could not open PortAudio input device, will retry.
ALSA lib pcm_dmix.c:1035:(snd_pcm_dmix_open) The dmix plugin supports only playback stream
[TUHH_INFO	] Could not open PortAudio input device, will retry.
ALSA lib pcm_dmix.c:1035:(snd_pcm_dmix_open) The dmix plugin supports only playback stream
[TUHH_INFO	] Could not open PortAudio input device, will retry.
ALSA lib pcm_dmix.c:1035:(snd_pcm_dmix_open) The dmix plugin supports only playback stream
ALSA lib pcm_dmix.c:1099:(snd_pcm_dmix_open) unable to open slave
ALSA lib pcm_dmix.c:1099:(snd_pcm_dmix_open) unable to open slave
ALSA lib pcm_dmix.c:1099:(snd_pcm_dmix_open) unable to open slave
[TUHH_INFO	] Could not open PortAudio input device, will retry.
ALSA lib pcm_dmix.c:1035:(snd_pcm_dmix_open) The dmix plugin supports only playback stream
ALSA lib pcm_dmix.c:1099:(snd_pcm_dmix_open) unable to open slave
ALSA lib pcm_dmix.c:1099:(snd_pcm_dmix_open) unable to open slave
ALSA lib pcm_dmix.c:1099:(snd_pcm_dmix_open) unable to open slave
[TUHH_INFO	] Could not open PortAudio input device, will retry.
ALSA lib pcm_dmix.c:1035:(snd_pcm_dmix_open) The dmix plugin supports only playback stream
ALSA lib pcm_dmix.c:1099:(snd_pcm_dmix_open) unable to open slave
ALSA lib pcm_dmix.c:1099:(snd_pcm_dmix_open) unable to open slave
ALSA lib pcm_dmix.c:1099:(snd_pcm_dmix_open) unable to open slave
[TUHH_INFO	] Could not open PortAudio input device, will retry.
ALSA lib pcm_dmix.c:1035:(snd_pcm_dmix_open) The dmix plugin supports only playback stream
ALSA lib pcm_dmix.c:1099:(snd_pcm_dmix_open) unable to open slave
ALSA lib pcm_dmix.c:1099:(snd_pcm_dmix_open) unable to open slave
ALSA lib pcm_dmix.c:1099:(snd_pcm_dmix_open) unable to open slave
[TUHH_INFO	] Could not open PortAudio input device, will retry.
[TUHH_ERROR	] Exception in NaoInterface or TUHH:
[TUHH_ERROR	] No Default input device found.
```
When starting Luc, everything looks fine, but he does not respond to pressing the chest button. After some time the chest light becomes red and he does nothing.