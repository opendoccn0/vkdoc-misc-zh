# CSS 可视化工具

要构建一个 JavaScript 应用，我们将实现图中概述的逻辑。让我们来看一个 CSS 可视化工具。

CSS 可视化工具是一种使用 DOM 元素以及 CSS3 动画和变换，通过 `LeapMotionJS` 框架创建的视觉效果。`LeapMotionJS` 框架可在 GitHub（`https://github.com/leapmotion/leapjs`）上下载。

下载整个代码仓库，如图 9-2 所示。

![A434794_1_En_9_Fig2_HTML.jpg](img/A434794_1_En_9_Fig2_HTML.jpg)  

_ 图 9-2. 下载仓库 _

当保存完毕后，将得到一个名为 `Leap-js-master.zip` 的压缩文件。使用任意解压工具解压该文件。所有示例都将位于 `examples` 文件夹中（图 9-3）。

![A434794_1_En_9_Fig3_HTML.jpg](img/A434794_1_En_9_Fig3_HTML.jpg)  

_ 图 9-3. Examples 文件夹包含演示程序 _

该应用的代码如程序清单 9-1 所示。我们将使用 `LeapMotion` JavaScript 库，它与 Leap Motion 控制器配合使用。

动画通过使用 CSS3 进行样式设置来实现，手指检测和手部模块在 `style` 标签内完成。其中有 `movefinger` 和 `movesphere` 两个函数，它们利用 `LeapJS` 框架进行手指和手部检测。

我们使用 `Leap.loop` 捕获帧数据；在其内容中，我们同时捕获手指和手部数据。

```
Leap.loop(function (frame) {
//content
});
```

_ 程序清单 9-1. Leap 循环 _

代码的另一部分创建用于检测手指和手部运动的点，所有这些都在 CSS3 的能力范围内完成（程序清单 9-2）。

# DOM Visualizer - Leap

```
function moveFinger(Finger, posX, posY, posZ) {
Finger.style.webkitTransform = "translate3d("+posX+"px, "+posY+"px, "+posZ+"px)";
}
function moveSphere(Sphere, posX, posY, posZ, rotX, rotY, rotZ) {
Sphere.style.webkitTransform = Sphere.style.mozTransform =
Sphere.style.transform = "translateX("+posX+"px) translateY("+posY+"px) translateZ("+posZ+"px) rotateX("+rotX+"deg) rotateY(0deg) rotateZ(0deg)";
}
var fingers = {};
var spheres = {};
Leap.loop(function(frame) {
var seenFingers = {};
var handIds = {};
if (frame.hands === undefined ) {
var handsLength = 0
} else {
var handsLength = frame.hands.length;
}
for (var handId = 0, handCount = handsLength; handId != handCount; handId++) {
var hand = frame.hands[handId];
var posX = (hand.palmPosition[0]*3);
var posY = (hand.palmPosition[2]*3)-200;
var posZ = (hand.palmPosition[1]*3)-400;
var rotX = (hand._rotation[2]*90);
var rotY = (hand._rotation[1]*90);
var rotZ = (hand._rotation[0]*90);
var sphere = spheres[hand.id];
if (!sphere) {
var sphereDiv = document.getElementById("sphere").cloneNode(true);
sphereDiv.setAttribute('id',hand.id);
sphereDiv.style.backgroundColor='#'+Math.floor(Math.random()*16777215).toString(16);
document.getElementById('scene').appendChild(sphereDiv);
spheres[hand.id] = hand.id;
} else {
var sphereDiv =  document.getElementById(hand.id);
if (typeof(sphereDiv) != 'undefined' && sphereDiv != null) {
moveSphere(sphereDiv, posX, posY, posZ, rotX, rotY, rotZ);
}
}
handIds[hand.id] = true;
}
for (handId in spheres) {
if (!handIds[handId]) {
var sphereDiv =  document.getElementById(spheres[handId]);
sphereDiv.parentNode.removeChild(sphereDiv);
delete spheres[handId];
}
}
for (var pointableId = 0, pointableCount = frame.pointables.length; pointableId != pointableCount; pointableId++) {
var pointable = frame.pointables[pointableId];
var newFinger = false;
if (pointable.finger) {
if (!fingers[pointable.id]) {
fingers[pointable.id] = [];
newFinger = true;
}
for (var partId = 0, length; partId != 4; partId++) {
var posX = (pointable.positions[partId][0]*3);
var posY = (pointable.positions[partId][2]*3)-200;
var posZ = (pointable.positions[partId][1]*3)-400;
var id = pointable.id+'_'+partId;
var finger = fingers[id];
if (newFinger) {
var fingerDiv = document.getElementById("finger").cloneNode(true);
fingerDiv.setAttribute('id', id);
fingerDiv.style.backgroundColor='#'+Math.floor(pointable.type*500).toString(16);
document.getElementById('scene').appendChild(fingerDiv);
fingers[pointable.id].push(id);
} else  {
var fingerDiv =  document.getElementById(id);
if (typeof(fingerDiv) != 'undefined' && fingerDiv != null) {
moveFinger(fingerDiv, posX, posY, posZ);
}
}
seenFingers[pointable.id] = true;
}
//var dirX = -(pointable.direction[1]*90);
//var dirY = -(pointable.direction[2]*90);
//var dirZ = (pointable.direction[0]*90);
}
}
for (var fingerId in fingers) {
if (!seenFingers[fingerId]) {
var ids = fingers[fingerId];
for (var index in ids) {
var fingerDiv =  document.getElementById(ids[index]);
fingerDiv.parentNode.removeChild(fingerDiv);
}
delete fingers[fingerId];
}
}
document.getElementById('showHands').addEventListener('mousedown', function() {
document.getElementById('app').setAttribute('class','show-hands');
}, false);
document.getElementById('hideHands').addEventListener('mousedown', function() {
document.getElementById('app').setAttribute('class','');
}, false);
});
```

## CSS 样式代码

```css
*,*:before,*:after {
  margin: 0;
  padding: 0;
  border: 0;
  -webkit-box-sizing: border-box;
  -moz-box-sizing: border-box;
  box-sizing: border-box;
}
button {
  padding: .5em;
}
#app {
  position: absolute;
  width: 100%;
  height: 100%;
  font-size: 200%;
  overflow: hidden;
  background-color: #101010;
  -webkit-perspective: 1000;
}
#scene,
#scene:before {
  position: absolute;
  left: 50%;
  top: 50%;
  width: 40em;
  height: 40em;
  margin: -20em 0 0 -20em;
  border: 4px solid #A0A0A0;
  background-color: rgba(255,255,255,.1);
  background-image:
    -webkit-linear-gradient(rgba(255,255,255,.4) .1em, transparent .1em),
    -webkit-linear-gradient(0deg, rgba(255,255,255,.4) .1em, transparent .1em),
    -webkit-linear-gradient(rgba(255,255,255,.3) .05em, transparent .05em),
    -webkit-linear-gradient(0deg, rgba(255,255,255,.3) .05em, transparent .05em);
  background-size: 5em 5em, 5em 5em, 1em 1em, 1em 1em;
  background-position: -.1em -.1em, -.1em -.1em, -.05em -.05em, -.05em -.05em;
  transform-style: preserve-3d;
  -moz-transform-style: preserve-3d;
  -webkit-transform-style: preserve-3d;
  transform: rotateX(75deg);
  -moz-transform: rotateX(75deg);
  -webkit-transform: rotateX(75deg);
}
#scene {
  transform: rotateX(75deg);
  -moz-transform: rotateX(75deg);
  -webkit-transform: rotateX(75deg);
}
#scene:before {
  content: '';
  transform: rotateX(90deg) translateZ(19.5em) translateY(20em);
  -moz-transform: rotateX(90deg) translateZ(19.5em) translateY(20em);
  -webkit-transform: rotateX(90deg) translateZ(19.5em) translateY(20em);
}
.cube {
  background-color: red;
  transform-style: preserve-3d;
  -moz-transform-style: preserve-3d;
  -webkit-transform-style: preserve-3d;
  transform: translateX(19.5em) translateY(19.5em) translateZ(0em);
  -moz-transform: translateX(19.5em) translateY(19.5em) translateZ(0em);
  -webkit-transform: translateX(19.5em) translateY(19.5em) translateZ(0em);
}
.finger,
.sphere {
  position: absolute;
  left: 50%;
  top: 50%;
  width: 1em;
  height: 1em;
  margin: -.5em 0 0 -.5em;
  -webkit-transform-style: preserve-3d;
  -moz-transform-style: preserve-3d;
  transform-style: preserve-3d;
  -webkit-transform: translateX(14.5em) translateY(14.5em) translateZ(0);
  -moz-transform: translateX(14.5em) translateY(14.5em) translateZ(0);
  transform: translateX(14.5em) translateY(14.5em) translateZ(0);
}
.finger {
  opacity: .8;
}
.sphere {
  opacity: .3;
  display: none;
  font-size: 100px;
}
.show-hands .sphere {
  display: block;
}
.face {
  position: absolute;
  width: 1em;
  height: 1em;
  background-color: inherit;
  -webkit-transform-style: preserve-3d;
  -moz-transform-style: preserve-3d;
  transform-style: preserve-3d;
  -webkit-transform-origin: 0 0;
  -moz-transform-origin: 0 0;
  transform-origin: 0 0;
  -webkit-box-shadow: inset 0 0 0 1px rgba(255,255,255,.9);
  -moz-box-shadow: inset 0 0 0 1px rgba(255,255,255,.9);
  box-shadow: inset 0 0 0 1px rgba(255,255,255,.9);
}
.cube .face.tp {
  -webkit-transform: translateZ(1em);
  -moz-transform: translateZ(1em);
  transform: translateZ(1em);
}
.cube .face.ft {
  -webkit-transform: rotateX(90deg) translateZ(-1em);
  -moz-transform: rotateX(90deg) translateZ(-1em);
  transform: rotateX(90deg) translateZ(-1em);
}
.cube .face.bk {
  -webkit-transform: rotateX(90deg);
  -moz-transform: rotateX(90deg);
  transform: rotateX(90deg);
}
.cube .face.lt {
  -webkit-transform: rotateY(90deg) translateX(-1em);
  -moz-transform: rotateY(90deg) translateX(-1em);
  transform: rotateY(90deg) translateX(-1em);
}
.cube .face.rt {
  -webkit-transform: rotateY(90deg) translateX(-1em) translateZ(1em);
  -moz-transform: rotateY(90deg) translateX(-1em) translateZ(1em);
  transform: rotateY(90deg) translateX(-1em) translateZ(1em);
}
.finger .face.tp {
  -webkit-transform: translateZ(1em);
  -moz-transform: translateZ(1em);
  transform: translateZ(1em);
  height: 3em;
}
.finger .face.ft {
  -webkit-transform: rotateX(90deg) translateZ(-3em);
  -moz-transform: rotateX(90deg) translateZ(-3em);
  transform: rotateX(90deg) translateZ(-3em);
}
.finger .face.bk {
  -webkit-transform: rotateX(90deg);
  -moz-transform: rotateX(90deg);
  transform: rotateX(90deg);
}
.finger .face.lt {
  -webkit-transform: rotateY(90deg) translateX(-1em);
  -moz-transform: rotateY(90deg) translateX(-1em);
  transform: rotateY(90deg) translateX(-1em);
  height: 3em;
}
.finger .face.rt {
  -webkit-transform: rotateY(90deg) translateX(-1em) translateZ(1em);
  -moz-transform: rotateY(90deg) translateX(-1em) translateZ(1em);
  transform: rotateY(90deg) translateX(-1em) translateZ(1em);
  height: 3em;
}
```

显示手掌

隐藏手掌

### 清单 9-2. 一个 CSS 可视化工具

该应用将你的手掌输出为 Leap Motion 识别到的可视化图像（图 9-4）。

![A434794_1_En_9_Fig4_HTML.jpg](img/A434794_1_En_9_Fig4_HTML.jpg)
**图 9-4.** CSS 可视化工具

## 使用 ThreeJS

在下一个示例中，我们使用 `ThreeJS` 库。这个非常有用的 WebGL 库能够为网页创建出色的图形应用。`ThreeJS` 库可通过链接 [`https://threejs.org/`](https://threejs.org/) 获取。

让我们将 `ThreeJS` 与 `Leap Motion` 结合使用。我们需要使用 `ThreeJS` 的必要库，并在此基础上添加 `Leap Motion JS` 库。

我们将使用 `LeapJS` 框架，通过 `ThreeJS` 实现 WebGL 功能。

首先，让我们看看一个场景在 `ThreeJS` 中是如何渲染的（图 9-5）。

![A434794_1_En_9_Fig5_HTML.jpg](img/A434794_1_En_9_Fig5_HTML.jpg)
**图 9-5.** `ThreeJS` 场景流程

在 HTML5 页面中，我们添加 `Three.js` 库。然后在 `init()` 方法中声明我们将在场景中使用的变量。代码如下，用于创建一个场景：

```javascript
scene = new THREE.Scene();
```

之后，我们通过以下语句创建一个场景渲染器对象：

```javascript
Renderer = new THREE.Canvasrenderer;
```

接下来创建一个相机对象：

```javascript
camera = new THREE.PerspectiveCamera();
```

最后，我们添加网格和几何体，并渲染最终输出。

当我们添加 `LeapJS` 框架库时，我们遵循声明 `Leap.loop` 函数的相同方法，如前一个示例所述，在该示例中我们捕获了手部和手指的帧数据。获取帧并显示其 GUI 输出是通过声明为 `bonemeshes` 和 `jointmeshes` 的变量来处理的。

使用 `LeapJS` 插件（GitHub 下载包中包含所有插件）会提供两个入口：`handHold` 和 `handEntry`。`handHold` 变量提供手部数据，即当我们移动手时逐帧的坐标。`HandEntry` 跟踪手部何时进入 LeapMotion 控制器的范围以及何时离开范围。

代码如下所示的清单 9-3。

```html
骨骼手 - Leap

将手移过 Leap 上方以查看骨骼和骨骼基础。

即使没有 Leap，你也应该看到一个旋转的蓝色矩形，以确认你的 WebGL 正在工作。
```

// 注意：在基于此方法实现之前，你也可以直接获取`boneHand`插件，它能为你完成所有工作，且比这里的方法更优。

// https://developer.leapmotion.com/gallery/bone-hands

// 如果你想详细了解其工作原理，请继续阅读……

```javascript
var colors = [0xff0000, 0x00ff00, 0x0000ff];
var baseBoneRotation = (new THREE.Quaternion).setFromEuler(
  new THREE.Euler(Math.PI / 2, 0, 0)
);
Leap.loop({background: true}, {
  hand: function (hand) {
    hand.fingers.forEach(function (finger) {
      // 这是本示例的核心部分——在每一帧中定位圆柱体：
      finger.data('boneMeshes').forEach(function(mesh, i){
        var bone = finger.bones[i];
        mesh.position.fromArray(bone.center());
        mesh.setRotationFromMatrix(
          (new THREE.Matrix4).fromArray( bone.matrix() )
        );
        mesh.quaternion.multiply(baseBoneRotation);
      });
      finger.data('jointMeshes').forEach(function(mesh, i){
        var bone = finger.bones[i];
        if (bone) {
          mesh.position.fromArray(bone.prevJoint);
        } else {
          // 指尖关节球体的特殊情况：
          bone = finger.bones[i-1];
          mesh.position.fromArray(bone.nextJoint);
        }
      });
    });
    var armMesh = hand.data('armMesh');
    armMesh.position.fromArray(hand.arm.center());
    armMesh.setRotationFromMatrix(
      (new THREE.Matrix4).fromArray( hand.arm.matrix() )
    );
    armMesh.quaternion.multiply(baseBoneRotation);
    armMesh.scale.x = hand.arm.width / 2;
    armMesh.scale.z = hand.arm.width / 4;
    renderer.render(scene, camera);
  }
})
// 这两个 LeapJS 插件，handHold 和 handEntry，均来自上面包含的 leapjs-plugins。
// handHold 提供 hand.data
// handEntry 提供 handFound/handLost 事件。
.use('handHold')
.use('handEntry')
.on('handFound', function(hand){
  hand.fingers.forEach(function (finger) {
    var boneMeshes = [];
    var jointMeshes = [];
    finger.bones.forEach(function(bone) {
      // 创建关节
      // CylinderGeometry(radiusTop, radiusBottom, height, radiusSegments, heightSegments, openEnded)
      var boneMesh = new THREE.Mesh(
        new THREE.CylinderGeometry(5, 5, bone.length),
        new THREE.MeshPhongMaterial()
      );
      boneMesh.material.color.setHex(0xffffff);
      scene.add(boneMesh);
      boneMeshes.push(boneMesh);
    });
    for (var i = 0; i < finger.bones.length; i++) {
      // ...（代码其余部分）
    }
  });
});
```

### 清单 9-3. 使用 ThreeJS 和 Leap Motion 集成的代码

该应用的输出如图 9-6 所示。它通过酷炫的 3D 图形来追踪我们的手部动作。

![A434794_1_En_9_Fig6_HTML.jpg](img/A434794_1_En_9_Fig6_HTML.jpg)
**图 9-6.** 使用 Leap Motion 实现的 `ThreeJS`

## Windows 10 UWP 和 Leap Motion 控制器

在最后这部分，我们将使用 Windows 10 通用 Windows 平台 (UWP) 来实现 Leap Motion。我们将使用 `LeapCursorJS` 框架进行实现。我们将使用 Windows 10 UWP JavaScript 模板来完成工作。

让我们开始吧。首先你需要从 GitHub 下载 `LeapCursor.js` 框架（[`github.com/roboleary/LeapCursor.js`](https://github.com/roboleary/LeapCursor.js)）。

现在，你应该打开 `LeapCursor.js-master` 目录（图 9-7），并找到 `leapcursor-with-dependencies.min.js` 文件。稍后你需要将其复制到你创建的 Windows 10 UWP 项目的 JavaScript 文件夹中。

![A434794_1_En_9_Fig7_HTML.jpg](img/A434794_1_En_9_Fig7_HTML.jpg)
**图 9-7.** 复制所需的库

打开 Visual Studio 2015 并扩展 WinJS 应用模板（图 9-8）。

![A434794_1_En_9_Fig8_HTML.jpg](img/A434794_1_En_9_Fig8_HTML.jpg)
**图 9-8.** 为项目命名

在下一个屏幕中，设定目标版本并保持默认设置（图 9-9）。

![A434794_1_En_9_Fig9_HTML.jpg](img/A434794_1_En_9_Fig9_HTML.jpg)
**图 9-9.** 设定目标版本

将 `leapcursor-with-dependencies.min.js` 文件（来自 `LeapCursor.js` 主目录）复制并粘贴到 `js` 文件夹中（图 9-10）。

![A434794_1_En_9_Fig10_HTML.jpg](img/A434794_1_En_9_Fig10_HTML.jpg)
**图 9-10.** 复制 Leap 光标 JS 库

清单 9-4 展示了 `index.html` 页面中的编码逻辑。请注意我们如何通过包含以下依赖项来实现 Leap 光标：
```html
<script src="js/leapcursor-with-dependencies.min.js"></script>
```

得益于这一包含，你将看到一个能穿越画布窗口的手部光标。该 JS 文件与 `ThreeJS` 实现集成，使得生成的 Leap Motion 光标具有良好的 GUI 基础。

`bind` 函数监听 Leap Motion 手部追踪，其作用类似于鼠标光标。

```html
<!DOCTYPE html>
<html>
<head>
  <title>LeapWin10</title>
  <style>
    body {
      overflow-x: hidden;
    }
    p {
      font-family: Calibri;
      font-size: 25px;
      width: 60%;
      max-width: 750px;
      margin: 0 auto;
      padding: 10px;
      border: 10px solid #FFF;
      text-align: justify;
    }
    p.title {
      font-size: 50px;
      font-weight: bold;
      color: #6DCC44;
    }
    p a {
      font-weight: bold;
      color: #FFF;
      text-decoration: none;
      background: #47B6E0;
    }
    #click-notice {
      display: none;
      width: 550px;
      height: 580px;
      position: absolute;
      color: #6DCC44;
    }
    #click-notice .handlebar {
      float: left;
      font-size: 480px;
      line-height: 480px;
      font-family: Times New Roman;
    }
    #click-notice .notice {
      float: left;
      margin-top: 240px;
      padding: 10px;
      margin-left: -30px;
      background: #6DCC44;
      color: #FFF;
      font-size: 80px;
      line-height: 80px;
    }
    /**
    *
    */
    function bind(elm, evt, f) {
      if (elm.addEventListener) { elm.addEventListener(evt, f, false);
      } else if (elm.attachEvent) { elm.attachEvent('on' + evt, f); }
    }
  </style>
</head>
<body>
  <div id="click-notice">
    <div class="handlebar">CLICK!</div>
  </div>
</body>
</html>
```

**清单 9-4.** UWP Leap 逻辑的代码

该应用的输出效果如同你用手势控制移动（图 9-11）。它通过 Windows 10 UWP 使用 Leap Motion 追踪。

![A434794_1_En_9_Fig11_HTML.jpg](img/A434794_1_En_9_Fig11_HTML.jpg)
**图 9-11.** Leap 光标

现在让我们对这个光标做一些有趣的操作；我们来增大它的尺寸。下面这行代码将相应地改变它：
```javascript
leapCursor.setSize(200);
```

输出结果如图 9-12 所示。

![A434794_1_En_9_Fig12_HTML.jpg](img/A434794_1_En_9_Fig12_HTML.jpg)
**图 9-12.** 巨型光标

## 总结

在本章中，我们带你了解了如何将 JavaScript 与 Leap Motion 控制器集成。在我们的代码示例中，我们使用了 `ThreeJS` 平台与 Leap Motion 来获得最佳的图形效果。然后我们将 Leap Motion 与 Windows 10 UWP 进行了集成。