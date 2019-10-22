在接收到流媒体之后在切换到扬声器，在之前设置是无效的
```
try? AVAudioSession.sharedInstance().setCategory(.playback, mode: .default, options: .mixWithOthers)
try? AVAudioSession.sharedInstance().setActive(true)
```