字体分为全局字体和 Mod 字体  
全局字体：`Default\Sprites\UI\Fonts`  
Mod 字体：`Mods\[MODNAME]\Sprites\UI\Fonts`  

### XML 文件
（注：带问号的需要进一步研究）
- `font`：根节点
	- `voice`：此字体默认使用的说话声音  
	- `color`：字体颜色，十六进制颜色
	- `linespacing`：行间距  
	- `spritesheet`：所有的字符都在此节点下  
		- `sprite`：单个字符（属性：`name`->字符，支持 UTF8）  
			- `rect`：此字符在字体图像中的位置（属性：`x`、`y`->坐标，`w`、`h`->宽高）  
			- `border`：边框（？）（属性：`x`、`y`->坐标，`z`、`w`->不明）  


修改行间距的效果：  
![修改前](https://raw.githubusercontent.com/XcantloadX/UnitaleFontMaker/master/images/wiki_linespacing_0.png)  
![修改后](https://raw.githubusercontent.com/XcantloadX/UnitaleFontMaker/master/images/wiki_linespacing_1.png)  

特殊字符的`sprite[name]`属性对应如下：  
```csharp
public string CheckSpecialChar(string str)
{
    switch(str)
    {
        case "/":
            return "slash";
        case ".":
            return "dot";
        case "|":
            return "pipe";
        case "\\":
            return "backslash";
        case ":":
            return "colon";
        case "?":
            return "questionmark";
        case "\"":
            return "doublequote";
        case "*":
            return "asterisk";
        case " ":
            return "space";
        case "<":
            return "lt";
        case ">":
            return "rt";
        case "&":
            return "ampersand";
    }
    return str;
}
```

各 XML 文件的说明  

|      文件名称      	|                      说明                      	|
|:------------------:	|:----------------------------------------------:	|
|     papyrus.xml    	|                        -                       	|
|      sans.xml      	|                        -                       	|
|    wingdings.xml   	|                        -                       	|
|     monster.xml    	|              气泡对话框使用的字体              	|
|  uibattlesmall.xml 	| LV、名称、玩家血量显示使用的字体，一般无需修改 	|
|  uidamagetext.xml  	|        伤害显示使用的字体，一般无需修改        	|
| uidamagetransp.xml 	|                      未知                      	|
|    uidialog.xml    	|      对话框使用的字体，即下面例子中的字体      	|


~~需要注意的是，原来 xml 中所带的字符在修改后都必须要有，否则游戏会抛异常~~  
经测试 CYF 不会，Unitale 会

### PNG 文件
基于 Unity Sprite 的坐标系，上面 xml 文件中提到的坐标都是**从左下角开始**   
如图  
![左下角](https://raw.githubusercontent.com/XcantloadX/UnitaleFontMaker/master/images/wiki_unity_coordinate.png)

放大后  
图中红色方框**内**的部分就是字符`A`的显示范围   
![放大后](https://raw.githubusercontent.com/XcantloadX/UnitaleFontMaker/master/images/wiki_unity_coordinate_zoomed.png)

那么，xml 文件中应该这样修改  
```xml
<sprite name="A">
    <rect x="0" y="0" w="10" h="10"/>
</sprite>
```

在游戏中的效果  
![游戏内](https://raw.githubusercontent.com/XcantloadX/UnitaleFontMaker/master/images/wiki_uidialog_ingame.png)


