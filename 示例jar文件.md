在release中下载文件后,按压缩包打开(强烈推荐7Zip),并在BOOT-INF/Classes/simpbot-bots/中找到.bot文件(支持多个,可以再建)并均按照第一个文件的格式写  
code=(去掉账号二字,输入你的账号)  
password=(去掉密码二字,输入你的密码)  
保存之后按照README中的食用方式在cmd中使用指令运行  
    
运行后如果是桌面环境,会出现GUI,如果非桌面环境,则会采取控制台的方式,总之会让你验证,步骤都大同小异,这里以GUI举例  
验证基本步骤  
1.在手机上登录你的QQ  
2.配置你的QQ账密(见Wiki)  
3.点bat运行jar文件  
4.如果在桌面环境下会出现GUI,在GUI中的URL一栏复制  
5.下载txcaptchahelper(详见库),并在验证码或请求码一栏中输入你复制的URL并点击下一步  
6.复制返回的ticket并将其输入至GUI中的ticket一栏中,按enter  
7.他很有可能会再跳出一个GUI,复制GUI中的网址,在浏览器中粘贴,选择一种方式验证  
8.关闭那个GUI  
9.给你的机器人发一条消息测试一下  
  
在property.properties内将Log设为false可以禁用日志