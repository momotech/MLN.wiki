# 继承关系 
> [RTCEngine](https://github.com/momotech/MLN/wiki/RTCEngine.ag) 

# 简介
<# nil #>

Lua RTC,包含声网，微辣，腾讯

# 构造方法
 [RTCEngine](https://github.com/momotech/MLN/wiki/RTCEngine-self-RTCEngine-number-number)(number rtcType, number appId)
 构造方法

# API
#### [joinChannel](https://github.com/momotech/MLN/wiki/RTCEngine-number-joinChannel)()
 加入频道

#### [leaveChannel](https://github.com/momotech/MLN/wiki/RTCEngine-number-leaveChannel)()
 离开频道

#### [setChannelKey](https://github.com/momotech/MLN/wiki/RTCEngine-self-setChannelKey-string)(string key)
 更新动态key

#### [changeRole](https://github.com/momotech/MLN/wiki/RTCEngine-self-changeRole-string)(string role)
 切换角色

#### [handleForeground](https://github.com/momotech/MLN/wiki/RTCEngine-self-handleForeground)()
 App进入前台时需要做的处理

#### [handleBackground](https://github.com/momotech/MLN/wiki/RTCEngine-self-handleBackground)()
 App退入后台时需要做的处理

#### [muteLocalAudio](https://github.com/momotech/MLN/wiki/RTCEngine-self-muteLocalAudio-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) mute)
 是否发送静音数据

#### [muteLocalMicRecording](https://github.com/momotech/MLN/wiki/RTCEngine-self-muteLocalMicRecording-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) mute)
 是否禁止麦克风录音 (只是mute麦克风声音, 而muteLocalAudio会mute本地所有声音)

#### [muteRemoteAudio](https://github.com/momotech/MLN/wiki/RTCEngine-self-muteRemoteAudio-boolean-number)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) mute, number uid)
 设置指定用户是否静音

#### [muteAllRemoteAudio](https://github.com/momotech/MLN/wiki/RTCEngine-self-muteAllRemoteAudio-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) mute)
 设置所有远端用户是否静音

#### [adjustMicRecordingVolume](https://github.com/momotech/MLN/wiki/RTCEngine-self-adjustMicRecordingVolume-)([](https://github.com/momotech/MLN/wiki/.ag) volume)
 调节麦克风音量

#### [audioVolumeReportInterval](https://github.com/momotech/MLN/wiki/RTCEngine-self-audioVolumeReportInterval-number-number)(number interval, number smooth)
 设置声音音量回调间隔（单位: ms）, 建议值 >=100ms, 如果<100ms很有可能不会回调, 如果禁止回调设为0即可

#### [audioProfile](https://github.com/momotech/MLN/wiki/RTCEngine-self-audioProfile-number-number)(number profile, number scenario)
 设置音频编码配置

#### [enableAudioEffect](https://github.com/momotech/MLN/wiki/RTCEngine-self-enableAudioEffect-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) enable)
 是否开启音效处理

#### [setAudioEffect](https://github.com/momotech/MLN/wiki/RTCEngine-self-setAudioEffect-number-number-number)(number type, number index, number value)
 设置音效

#### [enableAudioLoopback](https://github.com/momotech/MLN/wiki/RTCEngine-self-enableAudioLoopback-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) enable)
 是否开启耳返

#### [enableEchoCancellation](https://github.com/momotech/MLN/wiki/RTCEngine-self-enableEchoCancellation-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) enable)
 是否启用回声消除（仅iOS可用）

#### [playAudioEffect](https://github.com/momotech/MLN/wiki/RTCEngine-self-playAudioEffect-string-string-boolean-boolean)(string audioID, string filePath, [boolean](https://github.com/momotech/MLN/wiki/boolean.ag) loop, [boolean](https://github.com/momotech/MLN/wiki/boolean.ag) publish)
 播放音效

#### [stopAudioEffect](https://github.com/momotech/MLN/wiki/RTCEngine-self-stopAudioEffect-string)(string audioID)
 停止播放音效

#### [stopAllAudioEffect](https://github.com/momotech/MLN/wiki/RTCEngine-self-stopAllAudioEffect)()
 停止播放所有音效

#### [setVolumeEffects](https://github.com/momotech/MLN/wiki/RTCEngine-self-setVolumeEffects-string-number)(string id, number volume)
 实时调整播放音效文件音量

#### [playBGM](https://github.com/momotech/MLN/wiki/RTCEngine-self-playBGM-string-boolean-number)(string url, [boolean](https://github.com/momotech/MLN/wiki/boolean.ag) publish, number repeat)
 设置背景音乐播放

#### [pauseBGM](https://github.com/momotech/MLN/wiki/RTCEngine-self-pauseBGM)()
 暂停背景音乐播放

#### [resumeBGM](https://github.com/momotech/MLN/wiki/RTCEngine-self-resumeBGM)()
 恢复背景音乐播放

#### [stopBGM](https://github.com/momotech/MLN/wiki/RTCEngine-self-stopBGM)()
 停止背景音乐播放

#### [getBGMPosition](https://github.com/momotech/MLN/wiki/RTCEngine-number-getBGMPosition)()
 获取背景音乐当前播放进度

#### [getBGMDuration](https://github.com/momotech/MLN/wiki/RTCEngine-number-getBGMDuration)()
 获取背景音乐总时长

#### ~~enableRecordAudioReport(boolean enable)~~ [❌](https://github.com/momotech/MLN/wiki/RTCEngine-self-enableRecordAudioReport-boolean)
 是否开启原始声音回调（eg: 获取连线主播的声音）

#### [muteLocalVideo](https://github.com/momotech/MLN/wiki/RTCEngine-self-muteLocalVideo-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) mute)
 是否禁止视频上行

#### [muteRemoteVideo](https://github.com/momotech/MLN/wiki/RTCEngine-self-muteRemoteVideo-boolean-number)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) mute, number uid)
 停止拉取指定用户的视频流

#### [muteAllRemoteVideo](https://github.com/momotech/MLN/wiki/RTCEngine-self-muteAllRemoteVideo-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) mute)
 停止拉取所有远端的视频流

#### [setRemoteVideoStreamType](https://github.com/momotech/MLN/wiki/RTCEngine-self-setRemoteVideoStreamType-number-number)(number uid, number type)
 设置指定用户视频流的大小

#### [startAndPushVideo](https://github.com/momotech/MLN/wiki/RTCEngine-self-startAndPushVideo-string-View)(string file, [View](https://github.com/momotech/MLN/wiki/View.ag) surfaceView)
 播放视频并推流

#### [resumeVideo](https://github.com/momotech/MLN/wiki/RTCEngine-self-resumeVideo-View)([View](https://github.com/momotech/MLN/wiki/View.ag) surfaceView)
 恢复播放视频

#### [pauseVideo](https://github.com/momotech/MLN/wiki/RTCEngine-self-pauseVideo)()
 暂停视频

#### [stopVideo](https://github.com/momotech/MLN/wiki/RTCEngine-self-stopVideo)()
 停止视频

#### [pushVideoBuffer](https://github.com/momotech/MLN/wiki/RTCEngine-self-pushVideoBuffer-DataBuffer-number)([DataBuffer](https://github.com/momotech/MLN/wiki/DataBuffer.ag) buffer, number time)
 将视频数据推到远端（仅iOS可用）

#### [pushExternalAudioBuffer](https://github.com/momotech/MLN/wiki/RTCEngine-self-pushExternalAudioBuffer-DataBuffer)([DataBuffer](https://github.com/momotech/MLN/wiki/DataBuffer.ag) data)
 将外部音频数据混合到第三方SDK采集的数据中（仅iOS可用）

#### [changeVideoEncodeParam](https://github.com/momotech/MLN/wiki/RTCEngine-self-changeVideoEncodeParam-Size-number-number)([Size](https://github.com/momotech/MLN/wiki/Size.ag) resolution, number frameRate, number bitrate)
 修改推流视频数据的编码参数

#### [setRemoteVideoCanvas](https://github.com/momotech/MLN/wiki/RTCEngine-self-setRemoteVideoCanvas-View-number)([View](https://github.com/momotech/MLN/wiki/View.ag) container, number uid)
 设置视频画布用于展示拉到的视频流

#### [createSendStreamMessage](https://github.com/momotech/MLN/wiki/RTCEngine-self-createSendStreamMessage-string)(string message)
 创建并发送数据流 (注: 这里包装了创建和发送方法。)

#### [rtcType](https://github.com/momotech/MLN/wiki/RTCEngine-number-rtcType)()
 获取服务商类型

#### [appId](https://github.com/momotech/MLN/wiki/RTCEngine-self-appId-string)(string appId)
 设置APP标识

#### [appId](https://github.com/momotech/MLN/wiki/RTCEngine-string-appId)()
 获取APP标识

#### [channelKey](https://github.com/momotech/MLN/wiki/RTCEngine-self-channelKey-string)(string key)
 设置加入频道需要的动态key

#### [channelKey](https://github.com/momotech/MLN/wiki/RTCEngine-string-channelKey)()
 获取加入频道需要的动态key

#### [channelId](https://github.com/momotech/MLN/wiki/RTCEngine-self-channelId-string)(string cid)
 设置频道ID

#### [channelId](https://github.com/momotech/MLN/wiki/RTCEngine-string-channelId)()
 获取频道ID

#### [userId](https://github.com/momotech/MLN/wiki/RTCEngine-self-userId-number)(number uid)
 设置用户ID

#### [userId](https://github.com/momotech/MLN/wiki/RTCEngine-number-userId)()
 获取用户ID

#### [role](https://github.com/momotech/MLN/wiki/RTCEngine-self-role-number)(number type)
 设置用户角色

#### [role](https://github.com/momotech/MLN/wiki/RTCEngine-number-role)()
 获取用户角色

#### [musicVolume](https://github.com/momotech/MLN/wiki/RTCEngine-self-musicVolume-number)(number volume)
 设置背景音乐音量

#### [musicVolume](https://github.com/momotech/MLN/wiki/RTCEngine-number-musicVolume)()
 获取背景音乐音量

#### [enableVideo](https://github.com/momotech/MLN/wiki/RTCEngine-self-enableVideo-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) enable)
 设置是否开启视频模式

#### [enableVideo](https://github.com/momotech/MLN/wiki/RTCEngine-boolean-enableVideo)()
 获取是否开启视频模式

#### [videoBitRate](https://github.com/momotech/MLN/wiki/RTCEngine-self-videoBitRate-number)(number bitrate)
 设置视频码率

#### [videoBitRate](https://github.com/momotech/MLN/wiki/RTCEngine-number-videoBitRate)()
 获取视频码率

#### [videoFrameRate](https://github.com/momotech/MLN/wiki/RTCEngine-self-videoFrameRate-number)(number frameRate)
 设置视频帧率

#### [videoFrameRate](https://github.com/momotech/MLN/wiki/RTCEngine-number-videoFrameRate)()
 获取视频帧率

#### [videoResolution](https://github.com/momotech/MLN/wiki/RTCEngine-self-videoResolution-Size)([Size](https://github.com/momotech/MLN/wiki/Size.ag) resolution)
 设置视频分辨率

#### [videoResolution](https://github.com/momotech/MLN/wiki/RTCEngine-Size-videoResolution)()
 获取视频分辨率

#### [audioSampleRate](https://github.com/momotech/MLN/wiki/RTCEngine-self-audioSampleRate-number)(number SamplingRate)
 设置音频采样率

#### [audioSampleRate](https://github.com/momotech/MLN/wiki/RTCEngine-number-audioSampleRate)()
 获取音频采样率

#### [audioChannels](https://github.com/momotech/MLN/wiki/RTCEngine-self-audioChannels-number)(number channels)
 设置声道数

#### [audioChannels](https://github.com/momotech/MLN/wiki/RTCEngine-number-audioChannels)()
 获取声道数

#### [enableReconnect](https://github.com/momotech/MLN/wiki/RTCEngine-self-enableReconnect-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) enable)
 设置与服务器断开连接时是否允许重连

#### [enableReconnect](https://github.com/momotech/MLN/wiki/RTCEngine-boolean-enableReconnect)()
 获取与服务器断开连接时是否允许重连

#### [audioRouteToSpeakerphone](https://github.com/momotech/MLN/wiki/RTCEngine-self-audioRouteToSpeakerphone-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) useSpeakerphone)
 设置声音是否从扬声器输出, 默认true, 即从扬声器输出

#### [audioRouteToSpeakerphone](https://github.com/momotech/MLN/wiki/RTCEngine-boolean-audioRouteToSpeakerphone)()
 获取声音是否从扬声器输出

#### [enableV3Log](https://github.com/momotech/MLN/wiki/RTCEngine-self-enableV3Log-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) enable)
 设置是否启用V3日志

#### [enableV3Log](https://github.com/momotech/MLN/wiki/RTCEngine-boolean-enableV3Log)()
 获取是否启用V3日志

#### [rtcLogPath](https://github.com/momotech/MLN/wiki/RTCEngine-self-rtcLogPath-string)(string path)
 设置SDK日志路径（含日志文件名）

#### [rtcLogPath](https://github.com/momotech/MLN/wiki/RTCEngine-string-rtcLogPath)()
 获取SDK日志路径

#### [businessType](https://github.com/momotech/MLN/wiki/RTCEngine-self-businessType-number)(number type)
 设置业务类型

#### [businessType](https://github.com/momotech/MLN/wiki/RTCEngine-number-businessType)()
 获取业务类型

#### [videoInitBitRate](https://github.com/momotech/MLN/wiki/RTCEngine-self-videoInitBitRate-number)(number bitrate)
 声网属性，设置视频初始码率（iOS）

#### [videoInitBitRate](https://github.com/momotech/MLN/wiki/RTCEngine-number-videoInitBitRate)()
 声网属性，获取视频初始码率（iOS）

#### [hardwareDecode](https://github.com/momotech/MLN/wiki/RTCEngine-self-hardwareDecode-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) useHardware)
 声网属性，设置是否使用硬解码

#### [hardwareDecode](https://github.com/momotech/MLN/wiki/RTCEngine-boolean-hardwareDecode)()
 声网属性，获取是否使用硬解码

#### [preferFrameRate](https://github.com/momotech/MLN/wiki/RTCEngine-self-preferFrameRate-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) prefer)
 声网属性，设置是否降低图像质量来优先保证视频流畅度

#### [preferFrameRate](https://github.com/momotech/MLN/wiki/RTCEngine-boolean-preferFrameRate)()
 声网属性，获取是否降低图像质量来优先保证视频流畅度

#### [audioMixable](https://github.com/momotech/MLN/wiki/RTCEngine-self-audioMixable-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) mixable)
 声网属性，设置音频可否混合, 默认true

#### [audioMixable](https://github.com/momotech/MLN/wiki/RTCEngine-boolean-audioMixable)()
 声网属性，获取音频可否混合, 默认true

#### [disableIOAudioUnitBus1](https://github.com/momotech/MLN/wiki/RTCEngine-self-disableIOAudioUnitBus1-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) disable)
 微辣属性，设置是否禁止 I/O AudioUnit 声音采集, 默认为false

#### [disableIOAudioUnitBus1](https://github.com/momotech/MLN/wiki/RTCEngine-boolean-disableIOAudioUnitBus1)()
 微辣属性，设置是否禁止 I/O AudioUnit 声音采集, 默认为false（仅iOS可用）

#### [IOAudioUnitMode](https://github.com/momotech/MLN/wiki/RTCEngine-self-IOAudioUnitMode-number)(number mode)
 微辣属性，设置主播和观众的 I/O AudioUnit 模式配置（仅iOS可用

#### [IOAudioUnitMode](https://github.com/momotech/MLN/wiki/RTCEngine-number-IOAudioUnitMode)()
 微辣属性，获取主播和观众的 I/O AudioUnit 模式配置（仅iOS可用）

#### [userSign](https://github.com/momotech/MLN/wiki/RTCEngine-self-userSign-string)(string key)
 腾讯属性，设置腾讯进房key

#### [userSign](https://github.com/momotech/MLN/wiki/RTCEngine-string-userSign)()
 腾讯属性，获取腾讯进房key

