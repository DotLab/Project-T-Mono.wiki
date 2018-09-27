```csharp
easingType:
    0: sine in
    1: sine out
    2: sine inout
    3: quad in
    4: quad out
    5: quad inout
    6: cubic in
    7: cubic out
    8: cubic inout
    9: quart in
    10: quart out
    11: quart inout
    12: quint in
    13: quint out
    14: quint inout
    15: expo in
    16: expo out
    17: expo inout
    18: circ in
    19: circ out
    20: circ inout
    21: back in
    22: back out
    23: back inout
    24: elastic in
    25: elastic out
    26: elastic inout
    27: bounce in
    28: bounce out
    29: bounce inout
    30: linear

imgAttrId:
    0: interactable (bool isInteractable)
    1: position (float x, float y, float z)
    2: rotation (float rotZ)
    3: scale (float sclX, float sclY, float sclZ)
    4: alpha (float alpha)
    5: tint (float r, float g, float b)
    6: imgId (int imgId, int imgTransitionType)

imgSfxId:
    0: 闪烁
    1: 抖动

imgTransitionType:
    0: 淡出旧的同时淡入新的

camAttrId:
    0: isLocked (bool isLocked)
    1: position (float x, float y)
    2: zoom (float zoom)

camSfxId:
    0: 抖动

1.放置物件（带id）
    addImg(int id, int imgId)
        把一个alpha为0的img放入场景中，位置不定，命名为id（id: 场景中img的唯一标识，imgId: img素材索引）
    setImgAttr(int id, int imgAttrId = 1, float x, float y, float z)
        设置名称为id的一个img的位置为(x, y, z)
2.设置物件是否可交互（点击）
    setImgAttr(int id, int imgAttrId = 0, bool isInteractable)
        设置名称为id的一个img的是否可交互为isInteractable
3.物件Transition（平移旋转缩放、visible、淡入淡出（alpha）、染色（tint）、闪烁、抖动、立绘变换（就是换表情姿势，淡出旧的同时淡入新的）等等，后续可能还会添加）
    setImgAttrEased(int id, int imgAttrId = 1, float easingDuration, int easingType, float x, float y, float z)
    setImgAttrEased(int id, int imgAttrId = 2, float easingDuration, int easingType, float rotZ)
    setImgAttrEased(int id, int imgAttrId = 3, float easingDuration, int easingType, float sclX, float sclY, float sclZ)
    setImgAttrEased(int id, int imgAttrId = 4, float easingDuration, int easingType, float alpha)
    setImgAttrEased(int id, int imgAttrId = 5, float easingDuration, int easingType, float r, float g, float b)
    setImgAttrEased(int id, int imgAttrId = 6, float easingDuration, int easingType, int imgId, int imgTransitionType)
    playImgSfx(int id, int imgSfxId = 0, int imgSfxPresetId)
    playImgSfx(int id, int imgSfxId = 1, int imgSfxPresetId)
4.设置物件Props（3的不走Transition版本）
    setImgAttr(int id, int imgAttrId, ...)
5.移除物件
    rmImg(int id)
6.场景重置（当前场景结束，开始转场，可能不只是淡出效果）
    rmImg(int id = -1)
        移除所有img
    setImgAttrEased(int id = -1, int imgAttrId = 4, float easingDuration, int easingType, float alpha = 0)
        淡出所有img
7.聚焦相机（同时锁定相机，玩家不能拖动屏幕）
    setCamAttr(int camAttrId = 0, bool isLocked = true)
    setCamAttrEased(int camAttrId = 1, float easingDuration, int easingType, float x, float y)
    setCamAttrEased(int camAttrId = 2, float easingDuration, int easingType, float zoom)
8.解除聚焦（同时解除锁定相机）
    setCamAttr(int camAttrId = 0, bool isLocked = false)
9.相机效果（比如抖动（模拟塌方、地震），只会在锁定状态下使用，如果没锁定相机这个调用直接ignore就行）
    playCamSfx(int camSfxId = 0, int camSfxPresetId)

10.设置后续调用是否等待Transition结束后生效（也不一定是Transition，比如投骰子的动画（应该是骰子点数的帧随机播放几张然后停止播放），只要是有duringTime的都算）
    wait(int time = -1)
        等待所有transition结束
    wait(int time)
        等待time毫秒

PS：放置物件和移除物件不用transition效果，直接做就行。
放置物件一开始把alpha值设成0或者invisible，进场、退场效果专门用transition来做

// init scene with img0 as 1 at (100, 0, 0)
addImg(1, 0);
setImgAttr(0, 1, 100, 0, 0);
// wait 1 second
wait(1000);
// move 1 to (20, 20, 10) in 0.5 second, sine out
// fade in another img0 as 2 at (10, 20, 10) in second, sine in
setImgAttrEased(0, 1, 0.5f, 1, 20, 20, 10);
addImg(2, 0);
setImgAttr(2, 1, 20, 20, 10);
setImgAttrEased(0, 4, 0.5f, 1, 1);
// wait for previous transitions to finish
wait(-1);
// fade out all imgs in 2 seconds, cubic out
setImgAttrEased(-1, 4, 2, 7, 0);
// destroy all imgs when fade out finishes
wait(-1);
rmImg(-1);
```