
[ObjectAnimation](https://github.com/momotech/MLN/wiki/ObjectAnimation)

```lua
model(userData)
--写法1
colorAnim() {
    type = Color,
    from = Color(0xff0000),
    to = Color(0x0000ff),
    repeatCount = 3,
    duration = 2,
    delay = 0,
    start = userData.animStatus.start,
    pause = userData.animStatus.pause,
    resume = userData.animStatus.resume,
    stop = userData.animStatus.stop,
}

---
--- UI
ui {
    --- layout views
    
    Label("点我开始Color动画")
    .animation(colorAnim())
    .top(60)
    .padding(10, 30, 10, 30)
    .bgColor(Color(0xaaaaaa))
    .onClick(function()
        --写法1
        userData.animStatus.start = true
    end)
    ,
    Label("点我暂停Color动画")
    .top(30)
    .padding(10, 30, 10, 30)
    .bgColor(Color(0xaaaaaa))
    .onClick(function()
        userData.animStatus.start = false
        userData.animStatus.pause = true
    end)
    ,
    Label("点我开始PositionX动画")
    .padding(10, 30, 10, 30)
    .bgColor(Color(0xaaaaaa))
    .onClick(function()
        --写法2
        anim = ObjectAnimation(AnimProperty.PositionX, self)
        anim.duration(3).from(200).to(10)
        anim.start()
    end)
}.safeArea(SafeArea.TOP)

---
--- preview
local function preview()

    userData.animStatus = {
        start = false,
        pause = false,
        resume = false,
        stop = false }

end
```
