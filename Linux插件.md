### **gnome插件：**
1. 对于使用gnome桌面环境的用户，可使用[media-controls](https://github.com/stark81/media-controls)或者[dynamic-music-pill](https://extensions.gnome.org/extension/9334/dynamic-music-pill/ ) 来实现歌词显示。这两个插件开箱即用，无需进行额外设置即可正确识别本软件。
2. 该插件启动了一个dbus服务，实现了微秒级别的极低延迟的歌词接收和展示功能。对于过长的歌词，则实行滚动展示。
   <img width="560" alt="image" src="https://github.com/user-attachments/assets/703e21b9-0580-4b56-822e-41ac8b0e3365" />
3. 该插件可以正确显示本软件里的流媒体封面、本地歌曲封面等，实现统一的用户体验。

### **kde插件：**

提供一个别的小伙伴写的kde插件[vutronmusic-lyrics](https://github.com/cmachsocket/org.kde.plasma.vutronmusic-lyrics)

=============================================================

由于我这里没有使用kde的桌面环境，所以没有写相关的插件。但本程序提供了两个方式来获取当前的歌词信息；
1. 在mpris的元数据里，提供了两个字段分别为xesam:asText和xesam:lyricOffset。
   > 其中xesam:asText是歌词信息，内容格式常见的诸行歌词格式：`[00:00.000]烟火里的尘埃\n[00:01.200]作词：林夕\n`；目前疑似使用此种方式来获取歌词的插件为：[lyrica](https://github.com/chiyuki0325/lyrica)
   
   > xesam:lyricOffset是以秒为单位的歌词延迟，每次调整时都会更新一次元数据；

2. 本软件提供了一个api来获取当前的播放信息：`http://localhost:41830/local-asset/player`，请求后返回以下信息：
   <img width="421" height="191" alt="image" src="https://github.com/user-attachments/assets/7436e70d-0822-4627-ae72-46263c794144" />
   <img width="1906" height="724" alt="image" src="https://github.com/user-attachments/assets/fb45c8ad-149b-4917-9d6d-c106fd1a9261" />
   
   > 其中data.lyric是歌词，而data.currentTrack.offset是歌词延迟。