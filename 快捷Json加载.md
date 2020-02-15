> xyz.hstudio.hstudiolibrary.json.annotation.JsonUtils: 

```
/**
* 自动加载Json文件
*
* @param plugin   插件实例
* @param instance Json类实例
* @param file     Json文件
*/
<T> T load(final Plugin plugin, final T instance, final File file)
```

例子

1.首先，创建一个类用于储存配置信息，这里命名为Json
```
public class Json {
}
```

2.接着，在类中添加需要读的内容，在成员变量前使用@LoadJson注解，并在配置中添加该内容
```
/**
* 加载路径
**/
String path()
```
例子
```
public class Json {

    @LoadJson(path = "hello.text")
    public String hello_text = "你好";
    
}
```
json.json
```
{
  "hello":{
    "text:": "你好"
  }
}
```

3.然后，在主类的onEnable方法内使用插件的JsonUtils类来加载该Json，记得先生成Json文件
```

private final Json json = new Json();

@Override
public void onEnable(){
    File folder = this.getDataFolder();
    if(!folder.exists()){
        folder.mkdirs();
    }
    File jsonFile = new File(folder, "json.json");
    if(!jsonFile.exists()){
        saveResource("json.json", true);
    }
    JsonUtils.load(this, json, jsonFile);
}
```

4.最后，测试时，输出该变量
```
System.out.println(json.hello_text);
```

5.如何重载Json文件？再load一次
```
public void reload(){
    JsonUtils.load(this, json, jsonFile);
}
```