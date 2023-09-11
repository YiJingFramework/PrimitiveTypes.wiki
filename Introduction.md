# 简介

此包提供了一些关于易学的基本类型，包括阴阳、五行、天干、地支和卦等。这些类型都有比较完整的字符串相互转换、 json 序列化与等功能。但是这个包的主要目的是提供类型，也就是说，不提供它们相互之间的关联（除了卦是由阴阳组成的），比如没有取干支阴阳五行、五行生克等功能。这些功能会被置于 [YiJingFramework.EntityRelations](https://github.com/YiJingFramework/EntityRelations/wiki) 中。

## 五行

以五行为例，可以用以下方式直接获取 `Wuxing` ，或者把字符串和整形数字转换为 `Wuxing` ：

```csharp
using YiJingFramework.PrimitiveTypes;

var mu = Wuxing.Mu;
var shui = Wuxing.Parse(" 水 \t ");
_ = Wuxing.TryParse(" jin \t ", out var jin);

var huo = (Wuxing)6;
Console.WriteLine(huo); // Huo
```

倒数第二行的 `(Wuxing)6` ，虽然五行只有五个，但是可以看到，这种强制转换允许使用超过范围的值，具体的值是这样的：

|`i`|`w=(Wuxing)i`|`(int)w`|
|:-:|:-:|:-:|
|...|...|...|
|-2|金|3|
|-1|水|4|
|**0**|**木**|**0**|
|**1**|**火**|**1**|
|**2**|**土**|**2**|
|**3**|**金**|**3**|
|**4**|**水**|**4**|
|5|木|0|
|6|火|1|
|...|...|...|

这种转换主要是可以利用于直接用数学上的计算来获取生克之类，以及更方便通过 `switch` 进行匹配。一般情况下是不建议使用的，因为这些数字没有直接的实际意义。其提供的运算符 `+` 和 `-` 也是如此。

可以看出，其默认的 `ToString` 行为，是转为首字母大写的拼音，也支持传入 `"C"` 以使用中文：

```csharp
using YiJingFramework.PrimitiveTypes;

Console.WriteLine(Wuxing.Mu.ToString("G")); // Mu
Console.WriteLine(Wuxing.Mu.ToString("C")); // 木

Console.WriteLine(Wuxing.Huo); // Huo
Console.WriteLine($"{Wuxing.Huo:C}"); // 火

Console.WriteLine(Wuxing.Tu); // Tu
Console.WriteLine($"{Wuxing.Tu:C}"); // 土

Console.WriteLine(Wuxing.Jin); // Jin
Console.WriteLine($"{Wuxing.Jin:C}"); // 金

Console.WriteLine(Wuxing.Shui); // Shui
Console.WriteLine($"{Wuxing.Shui:C}"); // 水
```

> 其他语言不会再在这个包中支持，不过自己实现一个方法也是相对方便的，也可以借助 [YiJingFramework.EntityRelations](https://github.com/YiJingFramework/EntityRelations/wiki) 提供的扩展方法加以支持。

`Wuxing` 提供的 `Parse` 和 `TryParse` 方法，可以解析以上所有的结果，不区分大小写，首尾可以有空白字符。

除此之外，`Wuxing` 实现了 `IComparable` 、 `IEquatable` 和 `IEqualityOperators` 等接口，可以正确地支持排序和比较等行为，可以使用 `==` 等运算符进行比较。

## 天干地支

`Tiangan` 和 `Dizhi` 与 `Wuxing` 是非常相似的：

```csharp
using YiJingFramework.PrimitiveTypes;

var jia = Tiangan.Jia;
var yi = jia + 1;
var bing = yi.Next();
var ding = jia + 13;
var wu = ding.Next(-9);

var gui = jia - 1;

Console.WriteLine($"{jia} {yi} {bing} {ding:C}{wu:C}{gui:C}"); // Jia Yi Bing 丁戊癸
```

可以看出，干支也支持超过范围的值。但是与五行不同，它的序数是具有一定意义的，因此需要使用 `Index` 属性和 `FromIndex` 方法，而不是通过强制转换运算。而且它的值是从一开始的，具体如下表：

|`i`|`t=Tiangan.FromIndex(i)`|`t.Index`|
|:-:|:-:|:-:|
|...|...|...|
|-1|壬|9|
|0|癸|10|
|**1**|**甲**|**1**|
|**2**|**乙**|**2**|
|**3**|**丙**|**3**|
|**4**|**丁**|**4**|
|**5**|**戊**|**5**|
|**6**|**己**|**6**|
|**7**|**庚**|**7**|
|**8**|**辛**|**8**|
|**9**|**壬**|**9**|
|**10**|**癸**|**10**|
|11|甲|1|
|12|乙|2|
|...|...|...|

|`i`|`d=Dizhi.FromIndex(i)`|`d.Index`|
|:-:|:-:|:-:|
|...|...|...|
|-1|戌|11|
|0|亥|12|
|**1**|**子**|**1**|
|**2**|**丑**|**2**|
|**3**|**寅**|**3**|
|**4**|**卯**|**4**|
|**5**|**辰**|**5**|
|**6**|**巳**|**6**|
|**7**|**午**|**7**|
|**8**|**未**|**8**|
|**9**|**申**|**9**|
|**10**|**酉**|**10**|
|**11**|**戌**|**11**|
|**12**|**亥**|**12**|
|13|子|1|
|14|丑|2|
|...|...|...|

不过，由于结构体的限制，在使用 `default` 进行创建时，它的内部值会为零，不会调用任何的构造函数。因此，上述操作必须是存在额外开销的。考虑到这一问题，我们仍然提供了强制转换运算符，它返回的结果始终是 `Index - 1` ：

```csharp
using YiJingFramework.PrimitiveTypes;

Console.WriteLine((int)default(Wuxing)); // 0
Console.WriteLine(default(Tiangan).Index); // 1
Console.WriteLine(Dizhi.FromIndex(1).ToString("C")); // 子

Console.WriteLine((int)default(Tiangan)); // 0
Console.WriteLine(((Dizhi)0).ToString("C")); // 子
```

上两例也可以看到， `ToString` 方法也支持拼音和中文两种，具体结果如下表：

|天干|默认或`"G"`|`"C"`|
|:-:|:-:|:-:|
|甲|`"Jia"`|`"甲"`|
|乙|`"Yi"`|`"乙"`|
|丙|`"Bing"`|`"丙"`|
|丁|`"Ding"`|`"丁"`|
|戊|`"Wu"`|`"戊"`|
|己|`"Ji"`|`"己"`|
|庚|`"Geng"`|`"庚"`|
|辛|`"Xin"`|`"辛"`|
|壬|`"Ren"`|`"壬"`|
|癸|`"Gui"`|`"癸"`|

|地支|默认或`"G"`|`"C"`|
|:-:|:-:|:-:|
|子|`"Zi"`|`"子"`|
|丑|`"Chou"`|`"丑"`|
|寅|`"Yin"`|`"寅"`|
|卯|`"Mao"`|`"卯"`|
|辰|`"Chen"`|`"辰"`|
|巳|`"Si"`|`"巳"`|
|午|`"Wu"`|`"午"`|
|未|`"Wei"`|`"未"`|
|申|`"Shen"`|`"申"`|
|酉|`"You"`|`"酉"`|
|戌|`"Xu"`|`"戌"`|
|亥|`"Hai"`|`"亥"`|

## 阴阳

阴阳由于只存在两者可能，因此 `Yinyang` 与先前的五行和干支略有不同，内部是使用布尔值来表示的，提供了 `IsYang` 属性取得此值，也提供了相对应的构造方法。

除此之外，它不支持加减运算，但是支持布尔类型所具有的 `!` 运算符，以及 `&` 、 `|` 和 `^` 运算。但是我们不打算为它实现 `operator true` 和 `operator false` ，因为它本身并不是一个布尔值，上述的所有运算也都是只定义在两个 `Yinyang` 之间。

具体 `Yinyang` 的 `ToString` 结果如下表：

|阴阳|默认或`"G"`|`"C"`|
|:-:|:-:|:-:|
|阴|`"Yin"`|`"阴"`|
|阳|`"Yang"`|`"阳"`|

## 卦

卦是由若干具有阴阳属性的爻组成的。通常来说，我们用到的就是三根爻的八卦和六根爻的六十四卦，但是这里给出的 `Gua` 支持任意的爻数。

> 在 [YiJingFramework.PrimitiveTypes.GuaWithFixedCount](https://github.com/YiJingFramework/PrimitiveTypes.GuaWithFixedCount/wiki) 提供了只支持固定爻数的卦，从而能够及时在编译期发现错误。

`Gua` 其实就是一个不可变的有序的爻的集合，可以通过以下方式来创建 `Gua` ：

```csharp
using YiJingFramework.PrimitiveTypes;

var dui = new Gua(Yinyang.Yang, Yinyang.Yang, Yinyang.Yin);
Console.WriteLine(dui); // 110

var qian = new Gua(Enumerable.Repeat(Yinyang.Yang, 6));
Console.WriteLine(qian); // 111111
```

**注意：虽然顺序本身是可以颠倒的，但是使用时请统一按照序号小的在下、序号大的在上，即易气上行、先来居下、由下至上的顺序（所谓上下即常用的卦画的上下），如上例“阳阳阴”表示兑卦而非巽卦。包括 [YiJingFramework.EntityRelations](https://github.com/YiJingFramework/EntityRelations/wiki) 和 [YiJingFramework.Annotating.Zhouyi](https://github.com/YiJingFramework/Annotating.Zhouyi/wiki) 在内的各种包，都是按照由下至上的理解方式来提供功能的。**

`Gua` 实现了 `IReadOnlyList` ，因此可以当作列表使用。无论是通过索引器访问，还是通过 `foreach` 遍历，都是由下至上的顺序：

```csharp
using YiJingFramework.PrimitiveTypes;

var dui = new Gua(Yinyang.Yang, Yinyang.Yang, Yinyang.Yin);

Console.WriteLine(dui); // 110
Console.WriteLine($"{dui[0]} {dui[1]} {dui[2]}"); // Yang Yang Yin
Console.WriteLine($"{string.Join(',', dui)}"); // Yang,Yang,Yin
```

上例中我们也已经看到了 `Gua.ToString` 的效果，它使用 `'1'` 表示阳爻、 `'0'` 表示阴爻，从而把卦转为一个相对简短的字符串，也是先下后上的顺序。

同时，它也实现了 `Parse` 和 `TryParse` 等方法，以及 `IComparable` 、 `IEquatable` 和 `IEqualityOperators` 等接口，可以使用 `==` 等运算符进行比较。

最后， `Gua` 还可以被转换为 `byte[]` ：

```csharp
using YiJingFramework.PrimitiveTypes;

static IEnumerable<Yinyang> GetRandomLines()
{
    Random random = new Random(0);
    for (; ; )
        yield return (Yinyang)random.Next(0, 2);
}

var gua = new Gua(GetRandomLines().Take(30));
Console.WriteLine(gua); // 111101101000101011101110111110

var byteArray = gua.ToBytes();
Console.WriteLine(Convert.ToHexString(byteArray)); // 6F51775F

var gua2 = Gua.FromBytes(byteArray);
Console.WriteLine(gua == gua2); // True
```

不过，这种转换一般只会在非常特殊的场合下使用。而且即使需要使用，一般也不需要关注得到的 `byte[]` 具体是什么值，只需要知道它可以正确还原就足够了。如果确实想要了解相关细节，可以点击[这里](./Implementation-Details-Of-`Gua.ToBytes`)。
