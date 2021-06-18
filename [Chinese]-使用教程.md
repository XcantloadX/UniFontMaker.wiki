## 制作字体
1. 切换到`字符设置(Character Settings)`，点击`添加(Add)` 从 txt 文件添加里字符。  
或者，点击`从 Lua 文件夹导入`，选择`MOD/Lua`文件夹，然后程序会自动导入你的 Mod 中用到的所有字符（节省了加载时间）  
PS: 你可以在 `CharacterTemplate` 文件夹里找到常用汉字。通常来说， 字符越多，Mod 加载时间越长，具体取决于电脑性能  

2. 切到`导出设置`，选择`加载内置模板`中的任意一个。`uidialog`为旁白字体，`monster`为怪物气泡框字体

3. 点击 `Change Font` 选择一个字体，常见像素字体如下，下载地址自行搜索。（ **加粗的为个人推荐**）


uidialog:  

| 字体     	              | 大小 	| 行间距 	|
|-------------	              |------	|--------	|
| 宋体     	              | 四号 	| 30     	|
| **Zpix**     	              | 18 	| 30     	|
| **方正像素12/方正基础像素**       | 17(.25)	| 30     	| 
| [Unifont](https://51font.17font.com/detail/72b9c034738849b5b9ced0831077870f)                     | 18      | 30            |
| [mplus_hzk_12](https://github.com/Luckeee/mplus_hzk_12/tree/0.2)                                 | 18      | 30            |
| [ipix_12px](https://purestudio.itch.io/ipix)                                                     | 18      | 30            |
| Determination Sans(英文)    | 18 	| 30     	| 

预览图（图中字体大小均为 18 号）：  
[![R93MTI.png](https://z3.ax1x.com/2021/06/18/R93MTI.png)](https://imgtu.com/i/R93MTI)

monster:  
| 字体     	              | 大小 	| 行间距 	|
|-------------	              |------	|--------	|
| 宋体     	              | 11(.25) 	| 18     	|

4. 点击`图片预览(Image Preview)`，拉到最下面，看看是否所有字符都显示出来了。如果没有，转到`导出设置(Export Settings)`，修改图片大小。  
（如果你用的是模板里的常用汉字，一般至少需要 2000 * 2000，取决于字体大小）

5. 导出字体

## 安装字体
复制到`[MOD名称]\Sprites\UI\Fonts\`下覆盖即可  
不建议复制到`Default`目录下，这样会导致所有 Mod 加载速度变慢（如果你的字体有很多字的话）  
至于在对话中如何使用自定义名称的字体，参考 Unitale/CYF 的文档  

**注意：强烈建议每次更改字体之后重启游戏再测试（特别是 Unitale）！**

## 汉化 Mod
*TODO...*