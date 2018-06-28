# LangPack

这是一个可以用于为你对业务代码或底层库提供多语言环境的前端库。

## 安装和引用

通过执行以下命令，可以从 [npm](https://www.npmjs.com/package/langpack) 来安装。

```sh
npm i langpack
```

另外，你也可以直接下载打包后的JS脚本文件，并插入你的网页中，来进行使用。

具体安装和引用方法，请[点击此处](./anzhuang)来进行了解。

## 教程

首先需要引入包及希望使用的类和函数。

```typescript
import { Resources, setLanguage } from 'langpack'
```

如果你是直接在网页中通过`script`标签引入脚本，可以使用全局变量`LangPack`来获取所有类和属性。

```typescript
const { Resources, setLanguage } = LangPack;
```

然后你可以为你的 Web 应用创建一个资源集。

```typescript
const res = new Resources();
```

接下来，可以开始注册语言包。

```typescript
res.register({
    language: "en",
    strings: {
        hello: "Hello",
        bye: "Bye"
    }
});
res.register({
    language: ["zh-Hans", "zh-CN", "zh-SG"],
    strings: {
        hello: "你好",
        bye: "再见"
    }
});
```

随后，便可以获取具体的文本了。

```typescript
res.getLocaleString("hello");
```

如果你当前的系统为简体中文，那么以上会输出字符串`你好`。

你还可以非常简单地更新其中的字符串。

```typescript
// You can set the string in the specific language.
// The 1st argument is than language code, null for current.
res.setString(null, "hello", "嗨");
```

默认情况下，当前语言会来自浏览器。如果你需要强制修改语言，可以使用以下方法。

```typescript
setLanguage("en-US");
```

你还可以创建一个只读的实例，用于读取里面的内容，而不能进行注册、设置和更改。

```typescript
export res.readonly;
```

## 编译和测试

编译之前，需要先确保安装有 Gulp。然后执行以下命令即可编译。

```sh
gulp
```

编译之后，还可以通过执行以下命令来运行所有的单元测试。

```sh
npm test
```
