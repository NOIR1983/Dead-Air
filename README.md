# Dead Air

第一人称恐怖生存肉鸽，单人或最多四人联机。这里只放安装包，没有源代码。

**现在还没有正式版本。**

## 下载启动器

1. 打开 [启动器 Release](https://github.com/NOIR1983/Dead-Air/releases/tag/launcher)，下载 `DeadAir-Launcher.zip`。  
   直链：https://github.com/NOIR1983/Dead-Air/releases/download/launcher/DeadAir-Launcher.zip
2. 解压之前，右键压缩包 →「属性」→ 勾选 **「解除锁定」** →「确定」。
3. 解压到一个空文件夹（不要在压缩包里直接运行），双击 `DeadAir-Launcher.exe`，按提示「安装」游戏。
4. 想体验测试版：打开启动器「设置」→「测试版」→ 切换到「开」。测试版就是下面说的 `beta`；不打开就只看正式版 `stable`。

如果 Windows 提示“已保护你的电脑”，点“更多信息”再点“仍要运行”（程序没有数字签名）。启动器有新版时会自己提示。

## 玩家看这里

正式版在 [Releases](https://github.com/NOIR1983/Dead-Air/releases) 里名叫 `stable` 的那一条。启动器只认这一条，有新版会自己提示。

名叫 `beta` 的是内部测试包，可能进不去、可能坏档。

## 传包的人看这里

| Release 标签 | 放什么 | 启动器 |
| --- | --- | --- |
| `beta` | 刚打好、等着试玩的包，勾上“预发布” | 不认 |
| `stable` | 试玩没毛病、主人点过头的包 | 只认这里 |

1. 新包先传到 `beta`，试玩。
2. 没毛病，主人点头，把**同一份文件**传到 `stable`，别重新打包。
3. 等文件全部传完、核对过，**最后**才传 `manifest.json`。传上去那一刻，玩家就会收到更新。

- 安装包放 Releases，不要提交进分支：分支不收超过 100 MB 的文件。
- 传过的旧文件别删，回退要用。
- 这个仓库谁都看得见。密钥、存档、日志、源代码一律不要放进来。
