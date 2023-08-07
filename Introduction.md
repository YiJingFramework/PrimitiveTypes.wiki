# 简介

此包提供了一些关于易学的基本类型，包括阴阳、五行、天干、地支和卦等。这些类型都有比较完整的字符串相互转换、 json 序列化与等功能。但是这个包的主要目的是提供类型，也就是说，不提供它们相互之间的关联（除了卦是由阴阳组成的），比如没有取干支阴阳五行、五行生克等功能。这些功能会被置于 [YiJingFramework.EntityRelations](https://github.com/YiJingFramework/EntityRelations/wiki) 中。

## 五行

以五行为例，可以用以下方式直接获取 `Wuxing` ，或者把字符串和整形数字转换为 `Wuxing` ：

```csharp
using YiJingFramework.PrimitiveTypes;

var wood = Wuxing.Wood;
var water = Wuxing.Parse(" 水 \t ");
_ = Wuxing.TryParse(" metal \t ", out var metal);

var fire = (Wuxing)6;
```

最后一行的 `(Wuxing)6` ，虽然五行只有五个，但是可以看到，这种强制转换允许使用超过范围的值，具体的值是这样的：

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

这种转换主要是可以利用于某些特殊场景下的序列化，同时也方便直接用数学上的计算来获取生克之类，一般情况下是不建议使用的，因为这些数字没有直接的实际意义。其提供的运算符 `+` 和 `-` 也是如此。

其中进行 json 序列化和反序列化时，也不建议使用，因为我们已经为其添加了针对 `System.Text.Json` 的支持：

```csharp
using System.Text.Json;
using YiJingFramework.PrimitiveTypes;

var s = JsonSerializer.Serialize(Wuxing.Wood);
var wood = JsonSerializer.Deserialize<Wuxing>(s);

Console.WriteLine(s); // "Wood"
Console.WriteLine(wood); // Wood
```

可以看出，其默认的 json 序列化行为是把它转换为字符串储存，而非使用上述的整形数字，这是出于可读性的考虑。并且无论是 json 序列化还是 `ToString` 的默认行为，都是转为首字母大写的英语。如果需要，可以传入 `"C"` 以使用中文：

```csharp
using YiJingFramework.PrimitiveTypes;

Console.WriteLine(Wuxing.Wood.ToString("G")); // Wood
Console.WriteLine(Wuxing.Wood.ToString("C")); // 木

Console.WriteLine(Wuxing.Fire); // Fire
Console.WriteLine($"{Wuxing.Fire:C}"); // 火

Console.WriteLine(Wuxing.Earth); // Earth
Console.WriteLine($"{Wuxing.Earth:C}"); // 土

Console.WriteLine(Wuxing.Metal); // Metal
Console.WriteLine($"{Wuxing.Metal:C}"); // 金

Console.WriteLine(Wuxing.Water); // Water
Console.WriteLine($"{Wuxing.Water:C}"); // 水
```

> 其他语言不会再在这个包中支持，不过自己实现一个方法也是相对方便的，也可以借助 [YiJingFramework.EntityRelations](https://github.com/YiJingFramework/EntityRelations/wiki) 提供的扩展方法加以支持。

`Wuxing` 提供的 `Parse` 和 `TryParse` 方法，可以解析以上所有的结果，不区分大小写，首尾可以有空白字符。

除此之外，`Wuxing` 实现了 `IComparable` 、 `IEquatable` 和 `IEqualityOperators` 等接口，可以正确地支持排序和比较等行为，可以使用 `==` 等运算符进行比较。

## 天干地支

`Tiangan` 和 `Dizhi` 与 `Wuxing` 是非常相似的，唯一的不同的是天干地支具有序数的。因此它们除了可以和整形数字进行强转外，还直接提供了 `Index` 属性，以及一个有参数的构造函数：

```csharp
using YiJingFramework.PrimitiveTypes;

var jia = Tiangan.Jia;
var yi = new Tiangan(jia.Index + 1);
```

考虑到这种操作还可能非常频繁，因此还可以这样做：

```csharp
using YiJingFramework.PrimitiveTypes;

var jia = new Tiangan(1);
var yi = jia + 1;
var bing = yi.Next();
var ding = jia + 13;
var wu = ding.Next(-9);

var gui = jia - 1;

Console.WriteLine($"{jia:N} {yi:N} {bing:N} {ding:N} {wu:N} {gui:N}"); // 1 2 3 4 5 12
```

可以看出，干支也支持超过范围的值，而且与五行不同，是不包含零的，具体如下表：

|`i`|`t=(Tiangan)i`|`(int)t`|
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

|`i`|`d=(Dizhi)i`|`(int)d`|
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
|11|子|1|
|12|丑|2|
|...|...|...|

同时还可以看出，干支的 `ToString` 方法允许传入 `"N"` 以获取它的序数。具体的结果如下表：

|天干|默认或`"G"`或序列化|`"C"`|`"N"`|
|:-:|:-:|:-:|:-:|
|甲|`"Jia"`|`"甲"`|`"1"`|
|乙|`"Yi"`|`"乙"`|`"2"`|
|丙|`"Bing"`|`"丙"`|`"3"`|
|丁|`"Ding"`|`"丁"`|`"4"`|
|戊|`"Wu"`|`"戊"`|`"5"`|
|己|`"Ji"`|`"己"`|`"6"`|
|庚|`"Geng"`|`"庚"`|`"7"`|
|辛|`"Xin"`|`"辛"`|`"8"`|
|壬|`"Ren"`|`"壬"`|`"9"`|
|癸|`"Gui"`|`"癸"`|`"10"`|

|地支|默认或`"G"`或序列化|`"C"`|`"N"`|
|:-:|:-:|:-:|:-:|
|子|`"Zi"`|`"子"`|`"1"`|
|丑|`"Chou"`|`"丑"`|`"2"`|
|寅|`"Yin"`|`"寅"`|`"3"`|
|卯|`"Mao"`|`"卯"`|`"4"`|
|辰|`"Chen"`|`"辰"`|`"5"`|
|巳|`"Si"`|`"巳"`|`"6"`|
|午|`"Wu"`|`"午"`|`"7"`|
|未|`"Wei"`|`"未"`|`"8"`|
|申|`"Shen"`|`"申"`|`"9"`|
|酉|`"You"`|`"酉"`|`"10"`|
|戌|`"Xu"`|`"戌"`|`"11"`|
|亥|`"Hai"`|`"亥"`|`"12"`|

## 阴阳

阴阳由于只存在两者可能，因此 `Yinyang` 与先前的五行和干支略有不同，内部是使用布尔值来表示的，提供了 `IsYang` 属性取得此值，也提供了相对应的构造方法。

除此之外，它不支持加减运算，但是支持布尔类型所具有的 `!` 运算符，以及 `&` 、 `|` 和 `^` 运算。但是我们不打算为它实现 `operator true` 和 `operator false` ，因为它本身并不是一个布尔值，上述的所有运算也都是只定义在两个 `Yinyang` 之间。

同时，它不支持在 `ToString` 中使用 `"N"` ，也没有什么 `"B"` ，因为我们认为阳和阴并不能被 `"true"` 和 `"false"` 所表示。

> 地支当然也不能被数字表示。不过，如果拿给你一个数字，再说它现在表示一个地支，好像很自然就能猜到它就是那个序数。但是拿到一个 `true` ，我们说不太清楚它到底是阴还是阳，只能说它看起来比较符合阳的性质，总之不是那么直接。

具体 `Yinyang` 的 `ToString` 结果如下表：

|阴阳|默认或`"G"`或序列化|`"C"`|
|:-:|:-:|:-:|
|阴|`"Yin"`|`"阴"`|
|阳|`"Yang"`|`"阳"`|

## 卦

卦是由若干具有阴阳属性的爻组成的。通常来说，我们用到的就是三根爻的八卦和六根爻的六十四卦，但是这里给出的 `Gua` 支持任意的爻数。

> 在 [YiJingFramework.PrimitiveTypes.GuaWithFixedCount](https://github.com/YiJingFramework/PrimitiveTypes.GuaWithFixedCount/wiki) 提供了只支持固定爻数的卦，从而避免额外的爻数检查。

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

上例中其实我们也已经看到了 `Gua.ToString` 的效果，它使用 `'1'` 表示阳爻、 `'0'` 表示阴爻，从而把卦转为一个相对简短的字符串，也是先下后上的顺序。

同时，它也实现了 `Parse` 和 `TryParse` 等方法，支持 json 序列化。它也实现了 `IComparable` 、 `IEquatable` 和 `IEqualityOperators` 等接口，可以使用 `==` 等运算符进行比较。

除此之外， `Gua` 可以被转换为 `byte[]` ：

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

这种转换一般只会在非常特殊的场合下使用。而且即使需要使用，一般也不需要关注得到的 `byte[]` 具体是什么值，只需要知道它可以正确还原就足够了。如果确实想要了解相关细节，可以点击[这里](./Implementation-Details-Of-`Gua.ToBytes`)。

---

# Introduction

The English version is currently under maintenance...