> xyz.hstudio.hstudiolibrary.yaml.annotation.LoadConfig: 

```
/**
* 自动加载配置文件
*
* @param plugin   插件实例
* @param instance 配置文件类实例
* @param file     配置文件
* @param update   如果配置文件中没有所需的值，是否更新配置文件
*/
<T> T load(final Plugin plugin, final T instance, final File file, final boolean update)
```

例子

1.首先，创建一个类用于储存配置信息，这里命名为Config
```
public class Config {
}
```

2.接着，在类中添加需要读的内容，在成员变量前使用@LoadConfig注解，并在配置中添加该内容
```
/**
* 加载路径
**/
String path()
```
例子
```
public class Config {

    @LoadConfig(path = "hello")
    public String hello = "你好";
    
}
```
config.yml
```
hello: '你好'
```

3.然后，在主类的onEnable方法内使用插件的YamlUtils类来加载该配置，记得先生成配置文件
```

private final Config config = new Config();

@Override
public void onEnable(){
    File folder = this.getDataFolder();
    if(!folder.exists()){
        folder.mkdirs();
    }
    File configFile = new File(folder, "config.yml");
    if(!configFile.exists()){
        saveResource("config.yml", true);
    }
    YamlUtils.load(this, config, configFile, false);
}
```

4.最后，测试时，输出该变量
```
System.out.println(config.test);
```

5.如果想要自动更新配置，调用YamlUtils#load时将最后一个参数改为true即可。那么插件将在找不到配置文件内的某个值时，将成员变量原值添加到配置内。

6.如何重载配置文件？再load一次
```
public void reload(){
    YamlUtils.load(this, config, configFile, false);
}
```