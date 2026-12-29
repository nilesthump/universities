# Universities · 高校三维校园模型

[在线浏览高校目录](https://nilesthump.github.io/universities/)　·　[四平路校区](https://nilesthump.github.io/tongji-university/#siping)　·　[嘉定校区](https://nilesthump.github.io/tongji-university/#jiading)

每所学校独立建仓，校区在学校仓库内分别维护。总仓通过 Git submodule 固定已经收录的学校版本。

## 目录

| 学校 | 校区 | 模型下载 | 航拍与建模说明 |
| --- | --- | --- | --- |
| [同济大学](https://github.com/nilesthump/tongji-university) | 四平路 | [siping.glb](https://raw.githubusercontent.com/nilesthump/tongji-university/main/models/siping.glb) | [四平路](https://github.com/nilesthump/tongji-university/blob/main/sources-siping.md) |
| [同济大学](https://github.com/nilesthump/tongji-university) | 嘉定 | [jiading.glb](https://raw.githubusercontent.com/nilesthump/tongji-university/main/models/jiading.glb) | [嘉定](https://github.com/nilesthump/tongji-university/blob/main/sources-jiading.md) |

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

在总仓根目录运行以下命令，然后打开 [四平路](http://127.0.0.1:8000/index.html#siping) 或 [嘉定](http://127.0.0.1:8000/index.html#jiading)。

```sh
python -m http.server 8000 --bind 127.0.0.1 --directory tongji-university
```

模型供校园空间展示。楼高、建筑细节与植被存在估算，各学校仓库记录所用资料与覆盖范围。

## 维护子模块

修改和发布模型时，先在学校仓库提交并推送。再回到总仓，用 `git add tongji-university` 记录已验证的学校提交，检查 `git diff --cached --submodule=log` 后提交总仓。后续学校以独立仓库接入，使用 `git submodule add <学校仓库地址> <学校目录名>` 并更新上方目录。
