## 制作字体
1. 切换到`字符设置(Character Settings)`，点击`添加(Add)` 从 txt 文件添加里字符。你可以在 `CharacterTemplate` 文件夹里找到常用汉字。通常来说， 字符越多，Mod 加载时间越长，具体取决于电脑性能

2. 选择`字体名称(Font Name)`， `uidialog` 为对话框字体，`monster` 为怪物对话框字体。具体参考[这里](https://github.com/XcantloadX/UniFontMaker/wiki/%5BChinese%5D%E5%AD%97%E4%BD%93%E6%96%87%E4%BB%B6%E6%A0%BC%E5%BC%8F)

3. `行间距(Line Spacing)`一般不需要改

4. 点击 `Change Font` 选择一个字体，建议的字体如下，下载地址自行搜索。*TODO: 加入字体预览图*

TODO: 这个字体大小有点问题  
uidialog:  
| 字体     	              | 大小 	| 行间距 	|
|-------------	              |------	|--------	|
| 宋体     	              | 四号 	| 30     	|
| Zpix     	              | 15 	| 30     	|
| 方正像素 	              | 小二 	| 30     	| 
| Determination Sans(英文)    | 18 	| 30     	| 

monster:  
| 字体     	              | 大小 	| 行间距 	|
|-------------	              |------	|--------	|
| 宋体     	              | 10 	| 18     	|

5. 点击`图片预览(Image Preview)`，拉到最下面，看看是否所有字符都显示出来了。如果没有，转到`导出设置(Export Settings)`，修改图片大小。（如果你用的是模板里的常用汉字，一般至少需要 2000 * 2000）

6. 导出字体

## 安装字体
复制到`[MOD名称]\Sprites\UI\Fonts\`下覆盖即可  
不建议复制到`Default`目录下，这样会导致所有 Mod 加载速度变慢（如果你的字体有很多字的话）  
至于在对话中如何使用自定义名称的字体，参考 Unitale/CYF 的文档  

**注意：强烈建议每次更改字体之后重启游戏再测试（特别是 Unitale）！**

## 汉化 Mod
*TODO...*