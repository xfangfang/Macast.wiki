我在用一个Windows on arm的设备，只有VLC能调用硬件解码，就照着教程CTRL+H，弄出了一个VLC renderer，没有学过编程所以问题多多，希望大佬们能帮忙重写一份：
1. 投屏刚开始会有一大串字符显示满整个屏幕，目测是文件名
2. b站客户端投屏软件不能控制，应该是没拷贝到代码

~~凑活能用，硬解也有了~~


```
# Using VLC as DLNA media renderer
# this demo will print the media url when you push a media file through your phone

# Macast Metadata
# <macast.title>VLC Renderer</macast.title>
# <macast.renderer>VLCRenderer</macast.renderer>
# <macast.platform>WOA</macast.platform>
# <macast.version>0.1</macast.version>
# <macast.author>123456</macast.author>
# <macast.desc>Using VLC as DLNA media renderer</macast.desc>


# Copyright (c) 2021 by xfangfang. All Rights Reserved.
#
# Using VLC as DLNA media renderer
#

import os
import time
import threading
import subprocess
from macast import cli, gui
from macast.renderer import Renderer

VLC_PATH = '"C:\\Program Files\\VideoLAN\\VLC\\vlc.exe"'


class VLCRenderer(Renderer):
    def __init__(self):
        super(VLCRenderer, self).__init__()
        self.start_position = 0
        self.position_thread_running = True
        self.position_thread = threading.Thread(target=self.position_tick, daemon=True)
        self.position_thread.start()
        # a thread is started here to increase the playback position once per second
        # to simulate that the media is playing.

    def position_tick(self):
        while self.position_thread_running:
            time.sleep(1)
            self.start_position += 1
            sec = self.start_position
            position = '%d:%02d:%02d' % (sec // 3600, (sec % 3600) // 60, sec % 60)
            self.set_state_position(position)

    def set_media_stop(self):
        subprocess.Popen(['taskkill', '/f', '/im', 'vlc.exe']).communicate()
        self.set_state_transport('STOPPED')

    def set_media_url(self, url):
        self.set_media_stop()
        self.start_position = 0
        subprocess.Popen('{} "{}"'.format(VLC_PATH, url), shell=True)
        self.set_state_transport("PLAYING")

    def stop(self):
        super(VLCRenderer, self).stop()
        self.set_media_stop()
        print("VLC stop")

    def start(self):
        super(VLCRenderer, self).start()
        print("VLC start")


if __name__ == '__main__':
    gui(VLCRenderer())
    # or using cli to disable taskbar menu
    # cli(VLCRenderer())
```