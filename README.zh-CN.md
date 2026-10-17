<div align="right">

[English](README.md) · **[简体中文](README.zh-CN.md)**

</div>

# code-animation-playbook

把代码动画渲染成视频——语法高亮、排版、计时，连同配套音效。

<sub>JavaScript · Python · `render.js` 46 KB</sub>

---

## 做什么

吃进一段代码序列，产出逐帧动画：字符按指定顺序出现，语法高亮保持一致，节奏可以由音效提示单驱动。

```
render.js            渲染器（46 KB）
render_frames.js     逐帧序列输出
timeline.js          计时模型
sfx.py               音效生成
sfx_cues.json        提示单——第几帧放什么声音
metrics.py           计时与排版测量
encode.sh            帧序列合成视频
fonts/               打包的字体，保证输出可复现
```

## 两个要紧的细节

**字体是打包进来的。** 渲染文字却不带字体，输出就取决于那台机器装了什么——不同机器宽度不一样，动画会漂移。把字体文件一起发出去，是让输出可复现的唯一办法。

**计时是数据，不是代码。** `timeline.js` 读提示单，而不是把偏移量写死。改节奏就去改 `sfx_cues.json`，不用碰渲染器。

## 运行

```bash
npm install
node render_frames.js      # 输出帧序列
./encode.sh                # 帧序列合成视频
```

音效：

```bash
python sfx.py
```

## 路线图

见 [ROADMAP.md](ROADMAP.md)。

## 许可证

MIT
