# Universities · 高校三维校园模型

[在线浏览高校目录](https://nilesthump.github.io/universities/)　·　[四平路校区](https://nilesthump.github.io/tongji-university/walk.html?v=grounds1#siping)　·　[嘉定校区](https://nilesthump.github.io/tongji-university/walk.html?v=grounds1#jiading)

每所学校独立建仓，校区在学校仓库内分别维护。总仓通过 Git submodule 固定已经收录的学校版本。

## 同济大学第一人称漫游

点校区从校门进入，打开小地图可搜索建筑、球场、校园地标或教室。手机用摇杆移动、滑动转头，电脑用 WASD 和鼠标。靠近座位可坐下。小地图可切换校区和目的地。选「观察细节」可在讲台旁查看板书和家具。点放大镜或按 F 可放大两倍。

| [四平路 · 正门林荫道](https://nilesthump.github.io/tongji-university/walk.html?v=grounds1&start=lane#siping) | [嘉定 · 曹安公路校门](https://nilesthump.github.io/tongji-university/walk.html?v=grounds1#jiading) |
| --- | --- |
| ![四平路正门内](https://raw.githubusercontent.com/nilesthump/tongji-university/main/walk/siping-lane.jpg) | ![嘉定校名石](https://raw.githubusercontent.com/nilesthump/tongji-university/main/walk/jiading-stone.jpg) |

[毛像前 · 保留方柱](https://nilesthump.github.io/tongji-university/walk.html?v=grounds1&start=axis#siping)　·　[爱校路樱花段](https://nilesthump.github.io/tongji-university/walk.html?v=grounds1&start=cherry#siping)　·　[嘉定图书馆](https://nilesthump.github.io/tongji-university/walk.html?v=grounds1&start=library#jiading)　·　[朋园](https://nilesthump.github.io/tongji-university/walk.html?v=grounds1&start=朋园#jiading)

| [四平路 · 教学北楼](https://nilesthump.github.io/tongji-university/walk.html?v=grounds1&start=room#siping) | [嘉定 · 安楼](https://nilesthump.github.io/tongji-university/walk.html?v=grounds1&start=room#jiading) |
| --- | --- |
| ![四平路教室](https://raw.githubusercontent.com/nilesthump/tongji-university/main/walk/siping-room.jpg) | ![嘉定教室](https://raw.githubusercontent.com/nilesthump/tongji-university/main/walk/jiading-room.jpg) |
| [下载教学北楼室内模型](https://nilesthump.github.io/tongji-university/models/siping-interior.glb) | [下载安楼室内模型](https://nilesthump.github.io/tongji-university/models/jiading-interior.glb) |

室内 GLB 已用 Draco 压缩，[解码方法及高清渲染图](https://github.com/nilesthump/tongji-university#第一人称漫游)见学校仓库。两校区合计 12 个教学楼翼可进入。其余楼宇只展示外观。场景按米建模，楼高、树位、支路和室内布局含估算，详见[资料与覆盖范围](https://github.com/nilesthump/tongji-university/blob/main/walk/sources.md)。

## 鸟瞰和室外模型

| 学校 | 校区 | 模型下载 | 航拍与建模说明 |
| --- | --- | --- | --- |
| [同济大学](https://github.com/nilesthump/tongji-university) | [四平路](https://nilesthump.github.io/tongji-university/#siping) | [siping.glb](https://raw.githubusercontent.com/nilesthump/tongji-university/main/models/siping.glb) | [四平路](https://github.com/nilesthump/tongji-university/blob/main/sources-siping.md) |
| [同济大学](https://github.com/nilesthump/tongji-university) | [嘉定](https://nilesthump.github.io/tongji-university/#jiading) | [jiading.glb](https://raw.githubusercontent.com/nilesthump/tongji-university/main/models/jiading.glb) | [嘉定](https://github.com/nilesthump/tongji-university/blob/main/sources-jiading.md) |

| 四平路校区 · 图书馆双塔 | 嘉定校区 · 图书馆与湖岸 |
| --- | --- |
| ![四平路校区](https://raw.githubusercontent.com/nilesthump/tongji-university/main/previews/siping-detail.jpg) | ![嘉定校区](https://raw.githubusercontent.com/nilesthump/tongji-university/main/previews/jiading-detail.jpg) |

表格中的下载链接指向学校仓库的最新主分支。下列命令获取总仓记录的确切版本，包括各学校的源文件、模型与查看器。

```sh
git clone --recurse-submodules https://github.com/nilesthump/universities.git
cd universities
git submodule status
```

已有总仓工作区时运行 `git submodule update --init --recursive`。若只看同济，也可直接[下载学校仓库 ZIP](https://github.com/nilesthump/tongji-university/archive/refs/heads/main.zip)。总仓 ZIP 不包含子模块的文件。

## 浏览同济大学

在总仓根目录运行以下命令，然后打开 [四平路](http://127.0.0.1:8000/walk.html?v=grounds1#siping) 或 [嘉定](http://127.0.0.1:8000/walk.html?v=grounds1#jiading)。

```sh
python -m http.server 8000 --bind 127.0.0.1 --directory tongji-university
```

模型供校园空间展示。楼高、建筑细节与植被存在估算，各学校仓库记录所用资料与覆盖范围。

## 维护子模块

修改和发布模型时，先在学校仓库提交并推送。再回到总仓，用 `git add tongji-university` 记录已验证的学校提交，检查 `git diff --cached --submodule=log` 后提交总仓。后续学校以独立仓库接入，使用 `git submodule add <学校仓库地址> <学校目录名>` 并更新上方目录。
