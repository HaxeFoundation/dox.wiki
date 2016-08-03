The default theme has some [[arguments|Commandline-arguments-overview#default-theme-settings]] to customize it to your needs. This page contains commandline examples and its output.

### Example minimal settings
```
-cmd haxelib run dox -i bin/xml -o bin/api-minimal
```
![image](https://cloud.githubusercontent.com/assets/576184/17349508/bf57910c-591e-11e6-8c9a-0299772a59ac.png)


### Example basic settings - themeColor and title
```
-cmd haxelib run dox -i bin/xml -o bin/api-basic -D title "Great API documentation" -D themeColor 0x1294f6
```
![image](https://cloud.githubusercontent.com/assets/576184/17349515/da6adefe-591e-11e6-9ea0-06b7d82bed3b.png)


### Example - themeColor, textColor, title, website and logo
```
-cmd haxelib run dox -i bin/xml -o bin/api-advanced --title "Great API documentation" -D version "1.0.0 beta" -D website "http://haxe.org" -D logo "https://placehold.it/300x75/3c4db7" -D themeColor 0x1294F6 -D textColor 0x9BF1FB -D description "Just a perfect day to learn all about this framework!" -D source-path https://github.com/HaxeFoundation/haxe/blob/development/std/ -ex my.secret.pack
```
![image](https://cloud.githubusercontent.com/assets/576184/17349491/8d230e8c-591e-11e6-8a01-5fa3d0eb5062.png)

---

If these settings are not enough you might want to use/create [[Custom themes]].