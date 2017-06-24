# sublime        
1. Package Control Add Channel（添加自定义插件库）
说明：很少用到的功能，允许用户自己添加插件列表来源，其中的插件列表可以自定义。
2. Package Control Add Repository（添加插件到默认插件库）
说明：有些插件，作者并没有提交到 SublimeText的默认插件列表中，而是开源到 Github上。这时，我们无法使用 Package Control找到并安装这个插件。但是我又不想手动安装，怎么办呢？这时你就可以使用 Package Control Add Repository命令，把这个插件的 Github项目地址添加到插件自定义存储库中。
3. Package Control Disable Package（禁用某个插件）
说明：运行这个命令以后，会在列表中显示所有已安装的插件，包括 SublimeText内置的各种脚本和插件。通过鼠标或方向键选择要禁用的插件，回车即可。
4. Package Control Discover Packages（发现插件）
说明：运行这个命令后，会在浏览器中打开 https://packagecontrol.io/,也就是 Package Control的官网，大家可以使用这个网站的搜索框查找插件。
5. Package Control Enable Packages（启用插件）
说明：启用通过 Package Control Disable Package功能禁用的插件。
6. Package Control Install Packages（安装插件）
说明：这个应该是最常用的功能了。运行此命令以后，会联网获取默认插件库中的所有插件列表。大家可以输入关键词选择需要的插件。
7. Package Control List Packages（已装插件列表）
说明：通过这个命令，可以查看当前已经安装了哪些插件。
8. Package Control Remove Channel（删除自定义插件库）
说明：这个没啥好说的，是 Add Channel功能的反向。
9. Package Control Remove Package（删除某个插件）
说明：运行此命令后，会显示出你已经安装的插件，通过鼠标或方向键选择要删除的插件，回车即可。
10. Package Control Remove Repository（从默认插件库中删除自定义添加的插件）
说明：如果你没有使用 Package Control Add Repository功能添加过插件项目地址的话，这个命令不会起任何作用。
11. Package Control Satisfy Dependencies（升级某插件时，同时升级该插件依赖的插件或脚本）
说明：官方文档居然没有给出这个命令的说明 -_-! 百度没找到资料，狗爹还算给力，意思应该是升级某个插件时，同时升级这个插件所依赖的其他插件或其他东西。
12. Package Control Upgrade Package（更新插件）
说明：显示有可用更新的插件列表，并让用户选择他们想更新的插件。
13. Package Control Advanced Install Package（高级方式安装插件）
说明：坑爹命令！我以为有多么高级，原来就是批量安装插件而已。每个插件名字中间用半角逗号隔开。
14. Package Control Create Package File（提交你开发的插件）
说明：把你自己写的 SublimeText插件打包为 .sublime-package 后缀名的插件包文件，并提交到 Package Control的默认插件列表中。（如果通过的话，你的插件就会在 Install Package的列表中出现咯）
15. Package Control Install Local Dependency（安装本地支持插件\库）
说明：这个没搞明白，大体意思应该是从本地安装某些插件所需的支持文件（可能是其他插件或支持库）。
16. Package Control List Unmanaged Packages（列出不在 Package Control管辖下的插件）
说明：这个应该是自写插件的高手用的功能。菜鸟通过 Package Control安装的插件都在它的管理之下。
17. Package Control Upgrade/Overwrite All Packages（更新所有插件）
说明：更新所有已安装的插件，包括不是通过 Package Control安装的插件。注意：如果你正在开发一个 SublimeText插件，当心这个命令可能会覆盖掉你的插件哦（如果有同名插件的话）。    
http://www.wper8.com/103.html    

---------------

一打开sublime3，updating npm dependencies ←javascript completions