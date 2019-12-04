# 继承关系 
> [RTCEngine](https://github.com/momotech/MLN/wiki/RTCEngine) 

# 简介
<# nil #>

Lua RTC,包含声网，微辣，腾讯

# 构造方法
 [RTCEngine(number rtcType, number appId)](https://github.com/momotech/MLN/wiki/RTCEngine-self-RTCEngine-number-number)
 构造方法

# API
#### [joinChannel()](https://github.com/momotech/MLN/wiki/RTCEngine-number-joinChannel)
 加入频道

#### [leaveChannel()](https://github.com/momotech/MLN/wiki/RTCEngine-number-leaveChannel)
 离开频道

#### [setChannelKey(String key)](https://github.com/momotech/MLN/wiki/RTCEngine-self-setChannelKey-String)
 更新动态key

#### [changeRole(String role)](https://github.com/momotech/MLN/wiki/RTCEngine-self-changeRole-String)
 切换角色

#### [handleForeground()](https://github.com/momotech/MLN/wiki/RTCEngine-self-handleForeground)
 App进入前台时需要做的处理

#### [handleBackground()](https://github.com/momotech/MLN/wiki/RTCEngine-self-handleBackground)
 App退入后台时需要做的处理

#### [muteLocalAudio([boolean](https://github.com/momotech/MLN/wiki/boolean) mute)](https://github.com/momotech/MLN/wiki/RTCEngine-self-muteLocalAudio-boolean)
 是否发送静音数据

#### [muteLocalMicRecording([boolean](https://github.com/momotech/MLN/wiki/boolean) mute)](https://github.com/momotech/MLN/wiki/RTCEngine-self-muteLocalMicRecording-boolean)
 是否禁止麦克风录音 (只是mute麦克风声音, 而muteLocalAudio会mute本地所有声音)

#### [muteRemoteAudio([boolean](https://github.com/momotech/MLN/wiki/boolean) mute, number uid)](https://github.com/momotech/MLN/wiki/RTCEngine-self-muteRemoteAudio-boolean-number)
 设置指定用户是否静音

#### [muteAllRemoteAudio([boolean](https://github.com/momotech/MLN/wiki/boolean) mute)](https://github.com/momotech/MLN/wiki/RTCEngine-self-muteAllRemoteAudio-boolean)
 设置所有远端用户是否静音

#### [adjustMicRecordingVolume([](https://github.com/momotech/MLN/wiki/) volume)](https://github.com/momotech/MLN/wiki/RTCEngine-self-adjustMicRecordingVolume-)
 调节麦克风音量

#### [audioVolumeReportInterval(number interval, number smooth)](https://github.com/momotech/MLN/wiki/RTCEngine-self-audioVolumeReportInterval-number-number)
 设置声音音量回调间隔（单位: ms）, 建议值 >=100ms, 如果<100ms很有可能不会回调, 如果禁止回调设为0即可

#### [audioProfile(number profile, number scenario)](https://github.com/momotech/MLN/wiki/RTCEngine-self-audioProfile-number-number)
 设置音频编码配置

#### [enableAudioEffect([boolean](https://github.com/momotech/MLN/wiki/boolean) enable)](https://github.com/momotech/MLN/wiki/RTCEngine-self-enableAudioEffect-boolean)
 是否开启音效处理

#### [setAudioEffect(number type, number index, number value)](https://github.com/momotech/MLN/wiki/RTCEngine-self-setAudioEffect-number-number-number)
 设置音效

#### [enableAudioLoopback([boolean](https://github.com/momotech/MLN/wiki/boolean) enable)](https://github.com/momotech/MLN/wiki/RTCEngine-self-enableAudioLoopback-boolean)
 是否开启耳返

#### [enableEchoCancellation([boolean](https://github.com/momotech/MLN/wiki/boolean) enable)](https://github.com/momotech/MLN/wiki/RTCEngine-self-enableEchoCancellation-boolean)
 是否启用回声消除（仅iOS可用）

#### [playAudioEffect(string audioID, string filePath, [boolean](https://github.com/momotech/MLN/wiki/boolean) loop, [boolean](https://github.com/momotech/MLN/wiki/boolean) publish)](https://github.com/momotech/MLN/wiki/RTCEngine-self-playAudioEffect-string-string-boolean-boolean)
 播放音效

#### [stopAudioEffect(string audioID)](https://github.com/momotech/MLN/wiki/RTCEngine-self-stopAudioEffect-string)
 停止播放音效

#### [stopAllAudioEffect()](https://github.com/momotech/MLN/wiki/RTCEngine-self-stopAllAudioEffect)
 停止播放所有音效

#### [setVolumeEffects(string id, number volume)](https://github.com/momotech/MLN/wiki/RTCEngine-self-setVolumeEffects-string-number)
 实时调整播放音效文件音量

#### [playBGM(string url, [boolean](https://github.com/momotech/MLN/wiki/boolean) publish, number repeat)](https://github.com/momotech/MLN/wiki/RTCEngine-self-playBGM-string-boolean-number)
 设置背景音乐播放

#### [pauseBGM()](https://github.com/momotech/MLN/wiki/RTCEngine-self-pauseBGM)
 暂停背景音乐播放

#### [resumeBGM()](https://github.com/momotech/MLN/wiki/RTCEngine-self-resumeBGM)
 恢复背景音乐播放

#### [stopBGM()](https://github.com/momotech/MLN/wiki/RTCEngine-self-stopBGM)
 停止背景音乐播放

#### [getBGMPosition()](https://github.com/momotech/MLN/wiki/RTCEngine-number-getBGMPosition)
 获取背景音乐当前播放进度

#### [getBGMDuration()](https://github.com/momotech/MLN/wiki/RTCEngine-number-getBGMDuration)
 获取背景音乐总时长

#### ~~enableRecordAudioReport(boolean enable)~~ [❌](https://github.com/momotech/MLN/wiki/RTCEngine-self-enableRecordAudioReport-boolean)
 是否开启原始声音回调（eg: 获取连线主播的声音）

#### [muteLocalVideo([boolean](https://github.com/momotech/MLN/wiki/boolean) mute)](https://github.com/momotech/MLN/wiki/RTCEngine-self-muteLocalVideo-boolean)
 是否禁止视频上行

#### [muteRemoteVideo([boolean](https://github.com/momotech/MLN/wiki/boolean) mute, number uid)](https://github.com/momotech/MLN/wiki/RTCEngine-self-muteRemoteVideo-boolean-number)
 停止拉取指定用户的视频流

#### [muteAllRemoteVideo([boolean](https://github.com/momotech/MLN/wiki/boolean) mute)](https://github.com/momotech/MLN/wiki/RTCEngine-self-muteAllRemoteVideo-boolean)
 停止拉取所有远端的视频流

#### [setRemoteVideoStreamType(number uid, number type)](https://github.com/momotech/MLN/wiki/RTCEngine-self-setRemoteVideoStreamType-number-number)
 设置指定用户视频流的大小

#### [startAndPushVideo(string file, [View](https://github.com/momotech/MLN/wiki/View) surfaceView)](https://github.com/momotech/MLN/wiki/RTCEngine-self-startAndPushVideo-string-View)
 播放视频并推流

#### [resumeVideo([View](https://github.com/momotech/MLN/wiki/View) surfaceView)](https://github.com/momotech/MLN/wiki/RTCEngine-self-resumeVideo-View)
 恢复播放视频

#### [pauseVideo()](https://github.com/momotech/MLN/wiki/RTCEngine-self-pauseVideo)
 暂停视频

#### [stopVideo()](https://github.com/momotech/MLN/wiki/RTCEngine-self-stopVideo)
 停止视频

#### [pushVideoBuffer([DataBuffer](https://github.com/momotech/MLN/wiki/DataBuffer) buffer, number time)](https://github.com/momotech/MLN/wiki/RTCEngine-self-pushVideoBuffer-DataBuffer-number)
 将视频数据推到远端（仅iOS可用）

#### [pushExternalAudioBuffer([DataBuffer](https://github.com/momotech/MLN/wiki/DataBuffer) data)](https://github.com/momotech/MLN/wiki/RTCEngine-self-pushExternalAudioBuffer-DataBuffer)
 将外部音频数据混合到第三方SDK采集的数据中（仅iOS可用）

#### [changeVideoEncodeParam([Size](https://github.com/momotech/MLN/wiki/Size) resolution, number frameRate, number bitrate)](https://github.com/momotech/MLN/wiki/RTCEngine-self-changeVideoEncodeParam-Size-number-number)
 修改推流视频数据的编码参数

#### [setRemoteVideoCanvas([View](https://github.com/momotech/MLN/wiki/View) container, number uid)](https://github.com/momotech/MLN/wiki/RTCEngine-self-setRemoteVideoCanvas-View-number)
 设置视频画布用于展示拉到的视频流

#### [createSendStreamMessage(string message)](https://github.com/momotech/MLN/wiki/RTCEngine-self-createSendStreamMessage-string)
 创建并发送数据流 (注: 这里包装了创建和发送方法。)

#### [rtcType()](https://github.com/momotech/MLN/wiki/RTCEngine-number-rtcType)
 获取服务商类型

#### [appId(string appId)](https://github.com/momotech/MLN/wiki/RTCEngine-self-appId-string)
 设置APP标识

#### [appId()](https://github.com/momotech/MLN/wiki/RTCEngine-string-appId)
 获取APP标识

#### [channelKey(string key)](https://github.com/momotech/MLN/wiki/RTCEngine-self-channelKey-string)
 设置加入频道需要的动态key

#### [channelKey()](https://github.com/momotech/MLN/wiki/RTCEngine-string-channelKey)
 获取加入频道需要的动态key

#### [channelId(string cid)](https://github.com/momotech/MLN/wiki/RTCEngine-self-channelId-string)
 设置频道ID

#### [channelId()](https://github.com/momotech/MLN/wiki/RTCEngine-string-channelId)
 获取频道ID

#### [userId(number uid)](https://github.com/momotech/MLN/wiki/RTCEngine-self-userId-number)
 设置用户ID

#### [userId()](https://github.com/momotech/MLN/wiki/RTCEngine-number-userId)
 获取用户ID

#### [role(number type)](https://github.com/momotech/MLN/wiki/RTCEngine-self-role-number)
 设置用户角色

#### [role()](https://github.com/momotech/MLN/wiki/RTCEngine-number-role)
 获取用户角色

#### [musicVolume(number volume)](https://github.com/momotech/MLN/wiki/RTCEngine-self-musicVolume-number)
 设置背景音乐音量

#### [musicVolume()](https://github.com/momotech/MLN/wiki/RTCEngine-number-musicVolume)
 获取背景音乐音量

#### [enableVideo([boolean](https://github.com/momotech/MLN/wiki/boolean) enable)](https://github.com/momotech/MLN/wiki/RTCEngine-self-enableVideo-boolean)
 设置是否开启视频模式

#### [enableVideo()](https://github.com/momotech/MLN/wiki/RTCEngine-boolean-enableVideo)
 获取是否开启视频模式

#### [videoBitRate(number bitrate)](https://github.com/momotech/MLN/wiki/RTCEngine-self-videoBitRate-number)
 设置视频码率

#### [videoBitRate()](https://github.com/momotech/MLN/wiki/RTCEngine-number-videoBitRate)
 获取视频码率

#### [videoFrameRate(number frameRate)](https://github.com/momotech/MLN/wiki/RTCEngine-self-videoFrameRate-number)
 设置视频帧率

#### [videoFrameRate()](https://github.com/momotech/MLN/wiki/RTCEngine-number-videoFrameRate)
 获取视频帧率

#### [videoResolution([Size](https://github.com/momotech/MLN/wiki/Size) resolution)](https://github.com/momotech/MLN/wiki/RTCEngine-self-videoResolution-Size)
 设置视频分辨率

#### [videoResolution()](https://github.com/momotech/MLN/wiki/RTCEngine-Size-videoResolution)
 获取视频分辨率

#### [audioSampleRate(number SamplingRate)](https://github.com/momotech/MLN/wiki/RTCEngine-self-audioSampleRate-number)
 设置音频采样率

#### [audioSampleRate()](https://github.com/momotech/MLN/wiki/RTCEngine-number-audioSampleRate)
 获取音频采样率

#### [audioChannels(number channels)](https://github.com/momotech/MLN/wiki/RTCEngine-self-audioChannels-number)
 设置声道数

#### [audioChannels()](https://github.com/momotech/MLN/wiki/RTCEngine-number-audioChannels)
 获取声道数

#### [enableReconnect([boolean](https://github.com/momotech/MLN/wiki/boolean) enable)](https://github.com/momotech/MLN/wiki/RTCEngine-self-enableReconnect-boolean)
 设置与服务器断开连接时是否允许重连

#### [enableReconnect()](https://github.com/momotech/MLN/wiki/RTCEngine-boolean-enableReconnect)
 获取与服务器断开连接时是否允许重连

#### [audioRouteToSpeakerphone([boolean](https://github.com/momotech/MLN/wiki/boolean) useSpeakerphone)](https://github.com/momotech/MLN/wiki/RTCEngine-self-audioRouteToSpeakerphone-boolean)
 设置声音是否从扬声器输出, 默认true, 即从扬声器输出

#### [audioRouteToSpeakerphone()](https://github.com/momotech/MLN/wiki/RTCEngine-boolean-audioRouteToSpeakerphone)
 获取声音是否从扬声器输出

#### [enableV3Log([boolean](https://github.com/momotech/MLN/wiki/boolean) enable)](https://github.com/momotech/MLN/wiki/RTCEngine-self-enableV3Log-boolean)
 设置是否启用V3日志

#### [enableV3Log()](https://github.com/momotech/MLN/wiki/RTCEngine-boolean-enableV3Log)
 获取是否启用V3日志

#### [rtcLogPath(string path)](https://github.com/momotech/MLN/wiki/RTCEngine-self-rtcLogPath-string)
 设置SDK日志路径（含日志文件名）

#### [rtcLogPath()](https://github.com/momotech/MLN/wiki/RTCEngine-string-rtcLogPath)
 获取SDK日志路径

#### [businessType(number type)](https://github.com/momotech/MLN/wiki/RTCEngine-self-businessType-number)
 设置业务类型

#### [businessType()](https://github.com/momotech/MLN/wiki/RTCEngine-number-businessType)
 获取业务类型

#### [videoInitBitRate(number bitrate)](https://github.com/momotech/MLN/wiki/RTCEngine-self-videoInitBitRate-number)
 声网属性，设置视频初始码率（iOS）

#### [videoInitBitRate()](https://github.com/momotech/MLN/wiki/RTCEngine-number-videoInitBitRate)
 声网属性，获取视频初始码率（iOS）

#### [hardwareDecode([boolean](https://github.com/momotech/MLN/wiki/boolean) useHardware)](https://github.com/momotech/MLN/wiki/RTCEngine-self-hardwareDecode-boolean)
 声网属性，设置是否使用硬解码

#### [hardwareDecode()](https://github.com/momotech/MLN/wiki/RTCEngine-boolean-hardwareDecode)
 声网属性，获取是否使用硬解码

#### [preferFrameRate([boolean](https://github.com/momotech/MLN/wiki/boolean) prefer)](https://github.com/momotech/MLN/wiki/RTCEngine-self-preferFrameRate-boolean)
 声网属性，设置是否降低图像质量来优先保证视频流畅度

#### [preferFrameRate()](https://github.com/momotech/MLN/wiki/RTCEngine-boolean-preferFrameRate)
 声网属性，获取是否降低图像质量来优先保证视频流畅度

#### [audioMixable([boolean](https://github.com/momotech/MLN/wiki/boolean) mixable)](https://github.com/momotech/MLN/wiki/RTCEngine-self-audioMixable-boolean)
 声网属性，设置音频可否混合, 默认true

#### [audioMixable()](https://github.com/momotech/MLN/wiki/RTCEngine-boolean-audioMixable)
 声网属性，获取音频可否混合, 默认true

#### [disableIOAudioUnitBus1([boolean](https://github.com/momotech/MLN/wiki/boolean) disable)](https://github.com/momotech/MLN/wiki/RTCEngine-self-disableIOAudioUnitBus1-boolean)
 微辣属性，设置是否禁止 I/O AudioUnit 声音采集, 默认为false

#### [disableIOAudioUnitBus1()](https://github.com/momotech/MLN/wiki/RTCEngine-boolean-disableIOAudioUnitBus1)
 微辣属性，设置是否禁止 I/O AudioUnit 声音采集, 默认为false（仅iOS可用）

#### [IOAudioUnitMode(number mode)](https://github.com/momotech/MLN/wiki/RTCEngine-self-IOAudioUnitMode-number)
 微辣属性，设置主播和观众的 I/O AudioUnit 模式配置（仅iOS可用

#### [IOAudioUnitMode()](https://github.com/momotech/MLN/wiki/RTCEngine-number-IOAudioUnitMode)
 微辣属性，获取主播和观众的 I/O AudioUnit 模式配置（仅iOS可用）

#### [userSign(string key)](https://github.com/momotech/MLN/wiki/RTCEngine-self-userSign-string)
 腾讯属性，设置腾讯进房key

#### [userSign()](https://github.com/momotech/MLN/wiki/RTCEngine-string-userSign)
 腾讯属性，获取腾讯进房key

