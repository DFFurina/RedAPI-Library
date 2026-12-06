# RedAPI-Library

[RedAPI](https://github.com/DFFurina/RedAPI) 的投影库。10049 个 `.litematic`，13 个分组，约 417 MB。

单独开一个仓库是因为它太重，跟代码放在一起 clone 一次要等半天，也把主仓库的体积撑爆了。RedAPI 现在从这个仓库按需取文件，不再内置。

## 内容

| 目录 | 文件数 |
|------|--------|
| `g构建包` | 7296 |
| `f房屋,建筑大类` | 897 |
| `w往期视频` | 719 |
| `d雕像` | 363 |
| `z载具类` | 335 |
| `h红石机械,功能性建筑等` | 190 |
| `w武器武装,机甲,军事类 等` | 83 |
| `t天空建筑` | 61 |
| `s水相关建筑` | 29 |
| `j节日` | 27 |
| `s树木,绿植` | 19 |
| `z装饰,街区美化` | 17 |
| `d地形建筑` | 13 |

`index.json` 是索引，每个条目带路径、大小、sha1、尺寸和方块数——尺寸和方块数是从文件头的 NBT 里读出来的，不是猜的。

## 来源

[BV1AkkwBDEwf](https://www.bilibili.com/video/BV1AkkwBDEwf/) 那个「投影文件完整版」合集。原始分享在夸克网盘（`pan.quark.cn/s/be99cf0f78b6`），要登录才能下，这里放一份 clone 就能用的。

解包方式记在 [RedAPI 的 docs/SCRIPTS.md](https://github.com/DFFurina/RedAPI/blob/main/docs/SCRIPTS.md)：分享里其实是一个 388MB 的 WinRAR 自解压包，RAR5 数据从偏移 444416 开始，`7z x` 直接开就行。

## 怎么用

**直接 clone**（要全部文件）：

```bash
git clone https://github.com/DFFurina/RedAPI-Library.git
```

**只取一个文件**：拼 URL 就行，路径就是仓库里的相对路径。

```
https://raw.githubusercontent.com/DFFurina/RedAPI-Library/main/f房屋,建筑大类/xxx.litematic
```

**让 RedAPI 用它**：

```python
# 本地有 clone
REDAPI_LIBRARY=D:\RedAPI-Library
```

不放本地也行，RedAPI 会从 `index.json` 里读路径，下载时按镜像顺序去取。

## 许可

投影文件的版权归各原作者，这里只是收集了公开分享的一份。别拿去卖——原合集作者在文件名里写了好几遍这件事。
