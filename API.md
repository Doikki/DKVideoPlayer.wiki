介绍API之前先来介绍一下MediaPlayer的状态转换图，此图来自Google的开发文档
![](https://developer.android.com/images/mediaplayer_state_diagram.gif)

IjkPlayer虽然内部实现和MediaPlayer大相径庭，但暴露出来的API和MediaPlayer几乎是一模一样，状态转换的关系也大体相同，上图可以清晰看出各个状态的转换关系，这是理解整个播放器架构的关键所在.

# IjkVideoView
|方法名|简介|
|:---:|:---:|
|public void start()|开始播放的逻辑|
|protected void startPlay()|第一次播放|
|protected void startInPlaybackState()|播放状态下开始播放|
|public void pause()|暂停播放|