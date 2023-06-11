> 这里是自用的[MMLP](https://github.com/CFPAOrg/Minecraft-Mod-Language-Package/) wiki沙盒。可能会在这里不定期写一些东西，如果有朝一日能写完甚至可能会搬过去，不过现在就先这样吧。

# 本仓库的结构向导

这些内容在现状的CONTRIBUTING.md中是有的，但是这里的部分介绍可能更详细一些。

部分内容可能与[K部分]有关。

## 结构简图（来自CONTRIBUTING.md）
```text
Minecraft-Mod-Language-Package
  ├─.github --------------- // GitHub 相关配置文件
  ├─config ---------------- // 配置文件
  ├─projects -------------- // 翻译文件
  │ └─(Minecraft 版本) ---- // 不带 fabric 字样的是用于 Forge 的
  │   └─assets
  │     ├─(CurseForge 项目名称) ---- // 见下
  │     │ └─(命名空间) ------------- // 见下
  │     │   └─lang ----------------- // 语言文件文件夹
  │     │     ├─en_us.json --------- // 英文（US）语言文件
  │     │     └─zh_cn.json --------- // 简体中文（中国）语言文件
  │     ├─minecraft
  │     │ └─minecraft -------------- // Minecraft 原版使用的命名空间
  │     │   ├─font
  │     │   │ └─glyph_sizes.bin ---- // 全角标点修复文件
  │     │   └─textures
  │     │     └─font
  │     │       ├─unicode_page_20.png ---- // 生僻字兼容文件
  │     │       ├─unicode_page_9f.png ---- // 生僻字兼容文件
  │     │       └─unicode_page_e9.png ---- // 生僻字兼容文件
  │     ├─1UNKNOWN ----------------- // 存放不在 CurseForge 和 Modrinth 上发布的模组
  │     │   └─(命名空间)
  │     │     └─lang
  │     └─0-modrinth-mod ----------- // 存放仅发布在 Modrinth 上的模组
  │         └─(命名空间)
  │           └─lang
  └─src --------------- // 各种自动化工具的源码
    ├─Formatter ------- // 格式化工具，用于统一翻译文件格式
    ├─Language.Core 
    ├─Packer ---------- // 打包器，用于自动生成资源包文件并发布 Release
    ├─Spider ---------- // 爬虫，曾用于爬取热门模组的语言文件供翻译
    └─Uploader -------- // 上传器，用于将资源包文件上传到文件分发服务器
```

## 结构注解

### 资源文件

> **projects/**

这是一般译者主要操作的位置。

#### 标准位置

**仓库中的**路径格式：
```
./projects/[version]/assets/[mod-identifier]/[namespace]/[domain]/.../xxxx.yy
```

**打包后的**路径格式：
```
Minecraft-Mod-Langauge-Package-[version].zip/assets/[namespace]/[domain]/.../xxxx.yy
```

这里，`/.../`表示可能含更多的文件层级；除非完全了解更改的效果，否则，尽量保持这一部分与模组原有的文件位置相同。

- **[version]** | **(Minecraft 版本)** 文件所属的游戏版本。版本号后带fabric的表示**fabric端模组**，不带的为**forge端模组**或**共享版本**。这些标记是预定义的，不能任意修改；如需修改，需要一并改动仓库的配套工具集。
- **[mod-identifier]** | **(CurseForge 项目名称)** 模组的唯一标记符。目前而言，该项被用于**CFPABot**生成模组信息。<br>
  出于历史原因，这一项具有很多种标准，目前本仓库的要求是使用**Curseforge上发布用的项目名称**（Curseforge直链中用到的名称，例如`https://www.curseforge.com/minecraft/mc-mods/gregtech-intergalactical`中的`gregtech-intergalactical`），但有时也会用到其他的名称，如游戏加载使用的**模组id**等。<br>
  对于不在Curseforge上发行的内容，目前的要求是使用`0-modrinth-mod`（在Modrinth上发行）或`1UNKNOWN`（其他）；只要其他项正确，分发机制可以正确处理这些文件，尽管从逻辑上这是“同一模组”的文件。
- **[namespace]** | **(命名空间)** 资源包中，模组的资源位置标记符。不同模组可能使用同一命名空间（如GregtechCE的各种附属都采用的`gtadditions`这一命名空间（甚至是模组id）），同一模组也可能使用不同命名空间（如将手册的资源列入另一命名空间）；所以并没有用作**模组**的标识符。<br>
  如果语言文件是从模组文件中直接提取的，那么这一栏应当与其原路径`assets/<namespace>/...`中的部分相同；如果是从代码仓库提取的，一般也是同样的路径，但不排除有例外。
- **[domain]** Minecraft用于标记不同**资源类型**的标识符。除非完全了解更改的效果，否则，尽量保持原有的位置。<br>
  需要注意的是，如果该项为`font`或`textures`，打包机制将不会对这些文件进行后续加工，因为这里往往存在非文本文件；这些文件将会原样加入资源包。

#### 非标准位置

这里指在资源包内，但在标准位置外的文件。在处理这些文件前，请先验证其的确**在资源包内**，且能**从资源包正常加载**。所有这类文件都需要在`config\packer.json`（见后）中额外配置。

需要说明的是，**patchouli手册**的资源应当十分小心地处理：根据版本不同，其有着完全不同的处理办法，有时需要放在标准位置，有时必须用数据包加载，有时却完全不能加载。请在加入前做好充分的测试，如有必要，可以咨询相关人员。

- `pack.mcmeta`，`pack.png` 资源包基本信息，如版本号、说明文本，及资源包图像。
- `LICENSE` 随包分发的开源许可证副本。
- `README.md` 资源包的简短说明。（以后会改成.txt）

以上是默认存在的**资源包基础文件**。也可以加入其他的非标准文件，不过必须做好配置，并且说明理由。

#### packer-policy.json

这是一类特殊的资源文件。其放置在标准位置的**[namespace]**层级下，但并不会实际被加入资源包；相反，该文件用于控制打包器对该命名空间的选取逻辑，例如，从其他位置选取文本。<br>
一般而言，在从已有版本迁移翻译时，可能会用到该文件，以便更好地维护**文本统一性**；在向1.19的迁移过程中，已经有部分内容用到了此工具。在其他情况下，一般不需要这一工具。

该文件的格式可参见主库根目录中的`Packer-Index-Doc.md`，限于篇幅，这里就暂时不摘录了。

### 配置文件

> **config/**

除去`config/packer.json`以外，这里的文件一般不应随意改动，如果一定需要改动，应当充分说明理由；对`config/packer.json`的改动也应说明理由。

> 这里应该有一个文件注解，但是暂时没有。或许会弄个附录？

-------

[^ 目录](./%E7%9B%AE%E5%BD%95.md) <br>
[R.] <---  --->