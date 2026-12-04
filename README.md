# PRISM · 3D 卡包开箱

一个用 Three.js 实现的单文件 3D 卡包开箱交互网页。无需构建、无外部图片/音频资源，所有贴图由 Canvas 程序化绘制，音效由 WebAudio 实时合成。

## 玩法

1. 打开页面，卡包悬浮，约 1 秒后自动播放鎏金扫光。
2. 按住卡包向右拖拽撕开，中途松手会弹性回弹。
3. 撕满触发爆包：冲击波、镜头震动、纸屑与 5 张卡扇形弹出。
4. 按住鼠标横向扫过卡片即可连锁翻面。
5. 点击已翻开的卡进入 3D 视差检视，`ESC` 或再次点击退出。
6. 右上角可切换「暗房聚光 / 白昼展台」灯光主题；音效默认开启，首次交互自动激活。

## 技术要点

- Three.js（CDN importmap 引入，无需 npm 构建）
- 卡面插画为成套盲盒小猫角色设定，`art.js` 以 data URI 内嵌，规避 `file://` 下的 canvas 跨域污染
- Canvas 程序化生成卡包、卡背、信息面板、星级等全部版式与文字层
- 96 段 verlet 弹簧链模拟撕包手感
- WebAudio 合成撕包、爆包、翻卡音效
- UnrealBloomPass 泛光后期
- 自定义状态机：IDLE → LIGHT_SWEEP → TEAR_READY → TEARING → BURST → SPREAD → REVEAL → INSPECT → COLLECTION

## 卡面设定

五张卡对应五只盲盒小猫，主题色与稀有度成体系：

| 编号 | 卡名 | 角色 | 类别 | 稀有度 |
|------|------|------|------|--------|
| 001 | SUNSPOT | 日冕·阿阳（橘虎斑） | SOLAR | HOLO |
| 002 | STARDUST | 星轨·星野（银渐层） | ORIGIN | HOLO |
| 003 | NIGHTKEEPER | 遗物·墨守（黑猫） | RELIC | ULTRA |
| 004 | NEBULA WEAVER | 星云·织织（三花） | NEBULA | ULTRA |
| 005 | COSMOS FINALE | 终章·弥夜（布偶白猫） | COSMOS | SECRET |

插画文件为 `assets/card-00X.jpg`（904×880，与卡面插画窗口 1:1）。替换美术时只需改写 `art.js` 中对应键值，页面无需改动。

## 本地运行

直接双击打开 `index.html` 即可；若浏览器限制本地文件加载模块，可在目录内启动一个静态服务器：

```bash
python -m http.server 8080
```

然后访问 http://localhost:8080 。

> 页面依赖 `cdn.jsdelivr.net` 加载 Three.js，首次打开需要联网。

## 说明

本项目为交互演示与技术复刻，卡面美术均为程序化生成的原创占位视觉。

## 迭代记录

版本变更、参数调校依据与已知限制详见 [CHANGELOG.md](CHANGELOG.md)。
