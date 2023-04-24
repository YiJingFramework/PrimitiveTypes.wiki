> 为防编码问题，同时照顾对相关内容了解较浅的外国友人（这对我们来说应该大概或许是深入到血液中的 &doge ），除注释外，代码使用了全英语。考虑到用例也会涉及到很多类名和实际概念重名，中文反而更难说清，因此用例以全英文给出（就是懒不想写第二份）。若有难懂之处可以联系添加中文用例。

All the codes could be found in the solution directory `UseCases`.

# Yinyang And Gua

## `using`s

```csharp
using System.Diagnostics;
using System.Text.Json;
using YiJingFramework.PrimitiveTypes;
```

## to get or convert Yinyangs

```csharp
Yinyang yin = Yinyang.Yin;
Yinyang yang = new Yinyang(isYang: true);
Console.WriteLine($"{yin.ToString()}-{yang}-{yin.ToString("C")}-{yang:C}!");
Console.WriteLine();
// Output: Yin-Yang-阴-阳!

yang = Yinyang.Parse("                 阳     ");
_ = Yinyang.TryParse(" yANG \t\n", out yang);
// case-insensitive and allows white spaces preceding and trailing.

yin = (Yinyang)false;

Console.WriteLine($"-1 0 1 2: {(Yinyang)(-1)} {(Yinyang)0} {(Yinyang)1} {(Yinyang)2}");
Console.WriteLine();
// Output: -1 0 1 2: Yang Yin Yang Yang

Console.WriteLine($"2 -> {(int)((Yinyang)2)}");
Console.WriteLine();
// Output: 2 -> 1

var serialized = JsonSerializer.Serialize(yin);
var deserializedYin = JsonSerializer.Deserialize<Yinyang>(serialized);
Debug.Assert(yin == deserializedYin);
// json (de)serializable
```

## to do calculation on Yinyangs

```csharp
// Calculations on Yinyangs works as booleans (yang: true, yin: false).
Console.WriteLine($"yin&yang: {yin & yang} yin|yang: {yin | yang} yin^yang: {yin ^ yang} !yin: {!yin}");
// Output: yin&yang: Yin yin|yang: Yang yin^yang: Yang !yin: Yang
```

## to create Guas

```csharp
var duiTrigram = new Gua(Yinyang.Yang, Yinyang.Yang, Yinyang.Yin); // 兑

var lineArray = new Yinyang[] { Yinyang.Yin, Yinyang.Yang };
var shaoYang = new Gua(lineArray); // 少阳

static IEnumerable<Yinyang> GetRandomLines()
{
    Random random = new Random();
    for (; ; )
        yield return (Yinyang)random.Next(0, 2); // 0, 1 -> yin, yang
}
var randomGua = new Gua(GetRandomLines().Take(5)); // A Gua with five lines.

serialized = JsonSerializer.Serialize(randomGua);
var deserializedGua = JsonSerializer.Deserialize<Gua>(serialized);
Debug.Assert(randomGua == deserializedGua);
// json (de)serializable
```

## to use Guas as lists of lines
```csharp
Console.WriteLine(duiTrigram.Count);
Console.WriteLine();
// Output: 3

for (int i = 0; i < shaoYang.Count; i++)
    Console.Write(shaoYang[i]);
Console.WriteLine();
Console.WriteLine();
// Output: YinYang

foreach (var line in randomP)
    Console.Write(line);
Console.WriteLine();
Console.WriteLine();
// The output will be 5 random lines.
```

## to convert Guas to strings and parse back
```csharp
Console.WriteLine(duiTrigram.ToString()); // yang: 1, yin: 0, yang-yang-yin: 110
Console.WriteLine();
// Output: 110

Console.WriteLine(shaoYang);
Console.WriteLine();
// Output: 01

var r = Gua.TryParse("111011111", out var myGua);
// 111011111 -> yang-yang-yang-yin-yang-yang-yang-yang-yang
Debug.Assert(r is true);
Debug.Assert(myGua is not null);
Console.WriteLine(myGua[3]);
Console.WriteLine();
// Output: Yin

myGua = Gua.Parse(myGua.ToString()); // still the same
```


## to convert Guas to byte arrays and convert back

```csharp
// For this part,
// you don't have to understand what the result actually is.
// All you need to know is that it can be converted to the bytes without any loss,
// so you can choose to save or transmit your Guas with these methods.
// Actually we don't suggest to use this unless in size sensitive cases.

byte[] bytes = duiTrigram.ToBytes();
//
// yang -> 1, yin -> 0
// yang,yang,yin -> 1,1,0 (the left digits are at the lower bit)
// 
// Add a '1' to represent that it has ended: 1,1,0 -> 1,1,0,1
// 
// Expand to a complete byte:
// 1,1,0,1 -> 1,1,0,1, 0,0,0,0 (lower to higher) -> 0b0000_1011 (higher to lower)
//
Debug.Assert(bytes.Length == 1);
Console.WriteLine(Convert.ToString(bytes[0], 2));
Console.WriteLine();
// Output: 1011

bytes = myGua.ToBytes();
//
//    yang-yang-yang-yin - yang-yang-yang-yang - yang
// -> 1,1,1,0, 1,1,1,1, 1
// -> 1,1,1,0, 1,1,1,1, 1,1 
// -> (1110 1111) (1100 0000)
// -> 0b0000_1100 at bytes[1]
//    0b1111_0111 at bytes[0]
//
Debug.Assert(bytes.Length == 2);
Console.Write(Convert.ToString(bytes[0], 2));
Console.Write(" ");
Console.WriteLine(Convert.ToString(bytes[1], 2));
Console.WriteLine();
// Output: 11110111 11

var myGua2 = Gua.FromBytes(bytes);
Console.WriteLine(myGua2.Equals(myGua));
Console.WriteLine();
// Output: True
```

## to compare two Guas
```csharp
Console.WriteLine($"{myGua2.Equals(myGua)} " +
    $"{myGua2 == myGua} " +
    $"{myGua2.CompareTo(myGua)} " +
    $"{myGua2 != myGua}");
// Output: True True 0 False
```

# Wuxing

## `using`s

```csharp
using System.Diagnostics;
using System.Text.Json;
using YiJingFramework.PrimitiveTypes;
```

## to get or convert Wuxings

```csharp
Wuxing wood = Wuxing.Wood;

_ = Wuxing.TryParse(" metal \t\n", out Wuxing metal);
_ = Wuxing.TryParse(" 木 \t\n", out _);
// case-insensitive and allows white spaces preceding and trailing.

Wuxing fire = (Wuxing)6;
// we don't suggest this, unless you are (de)serializing it in size sensitive cases.
// ...
// -2: 金 Metal
// -1: 水 Water
// 0: 木 Wood *
// 1: 火 Fire *
// 2: 土 Earth *
// 3: 金 Metal *
// 4: 水 Water *
// 5: 木 Wood
// 6: 火 Fire
// ...

Console.WriteLine($"{fire.ToString()} {(int)fire} OVERCOMES {metal} {(int)metal}!");
Console.WriteLine($"{fire.ToString("C")}克{metal:C}");
Console.WriteLine();
// Output: Fire 1 OVERCOMES Metal 3!
// 火克金

var serialized = JsonSerializer.Serialize(wood);
var deserializedWood = JsonSerializer.Deserialize<Wuxing>(serialized);
Debug.Assert(wood == deserializedWood);
// json (de)serializable
```

# Tiangan And Dizhi

## `using`s

```csharp
using System.Diagnostics;
using System.Text.Json;
using YiJingFramework.PrimitiveTypes;
```

## to get or convert Tiangans and Dizhis

```csharp
Tiangan jia = new Tiangan(1);
_ = Tiangan.Jia;
_ = Tiangan.Parse(" jIA");
// case-insensitive and allows white spaces preceding and trailing.

Tiangan yi = jia.Next(); // the first Tiangan in front of Jia
Dizhi you = (Dizhi)(-2);
Dizhi shen = you.Next(-25); // the 25th Dizhi behind You
                            // It will be the same if you use '-1' or '11',
                            // since the Dizhis is a cycle with 12 elements.

var serialized = JsonSerializer.Serialize(you);
var deserializedYou = JsonSerializer.Deserialize<Dizhi>(serialized);
Debug.Assert(you == deserializedYou);
// json (de)serializable

// for Tiangan:
// ...
// -1: 壬 Ren *
// 0: 癸 Gui *
// 1: 甲 Jia *
// 2: 乙 Yi *
// 3: 丙 Bing *
// 4: 丁 Ding *
// 5: 戊 Wu *
// 6: 己 Ji *
// 7: 庚 Geng *
// 8: 辛 Xin *
// 9: 壬 Ren *
// 10: 癸 Gui *
// 11: 甲 Jia *
// 12: 乙 Yi *
// ...

// for Dizhi:
// ...
// -1: 戌 Xu *
// 0: 亥 Hai *
// 1: 子 Zi *
// 2: 丑 Chou *
// 3: 寅 Yin *
// 4: 卯 Mao *
// 5: 辰 Chen *
// 6: 巳 Si *
// 7: 午 Wu *
// 8: 未 Wei *
// 9: 申 Shen *
// 10: 酉 You *
// 11: 戌 Xu *
// 12: 亥 Hai *
// 13: 子 Zi *
// 14: 丑 Chou *
// ...

Console.WriteLine("Sexagenary Cycle:");
for (int i = 1; i <= 60; i++)
{
    Tiangan tiangan = new Tiangan(i);
    Dizhi dizhi = new Dizhi(i);
    Console.WriteLine($"{i:00}: {tiangan.ToString("C")}{dizhi:C} ({tiangan.ToString()} {dizhi})");
}
Console.WriteLine();
// Outputs: Sexagenary Cycle:
// 01: 甲子 (Jia Zi)
// 02: 乙丑 (Yi Chou)
// 03: 丙寅 (Bing Yin)
// 04: 丁卯 (Ding Mao)
// 05: 戊辰 (Wu Chen)
// 06: 己巳 (Ji Si)
// 07: 庚午 (Geng Wu)
// 08: 辛未 (Xin Wei)
// 09: 壬申 (Ren Shen)
// 10: 癸酉 (Gui You)
// 11: 甲戌 (Jia Xu)
// 12: 乙亥 (Yi Hai)
// 13: 丙子 (Bing Zi)
// 14: 丁丑 (Ding Chou)
// 15: 戊寅 (Wu Yin)
// 16: 己卯 (Ji Mao)
// 17: 庚辰 (Geng Chen)
// 18: 辛巳 (Xin Si)
// 19: 壬午 (Ren Wu)
// 20: 癸未 (Gui Wei)
// 21: 甲申 (Jia Shen)
// 22: 乙酉 (Yi You)
// 23: 丙戌 (Bing Xu)
// 24: 丁亥 (Ding Hai)
// 25: 戊子 (Wu Zi)
// 26: 己丑 (Ji Chou)
// 27: 庚寅 (Geng Yin)
// 28: 辛卯 (Xin Mao)
// 29: 壬辰 (Ren Chen)
// 30: 癸巳 (Gui Si)
// 31: 甲午 (Jia Wu)
// 32: 乙未 (Yi Wei)
// 33: 丙申 (Bing Shen)
// 34: 丁酉 (Ding You)
// 35: 戊戌 (Wu Xu)
// 36: 己亥 (Ji Hai)
// 37: 庚子 (Geng Zi)
// 38: 辛丑 (Xin Chou)
// 39: 壬寅 (Ren Yin)
// 40: 癸卯 (Gui Mao)
// 41: 甲辰 (Jia Chen)
// 42: 乙巳 (Yi Si)
// 43: 丙午 (Bing Wu)
// 44: 丁未 (Ding Wei)
// 45: 戊申 (Wu Shen)
// 46: 己酉 (Ji You)
// 47: 庚戌 (Geng Xu)
// 48: 辛亥 (Xin Hai)
// 49: 壬子 (Ren Zi)
// 50: 癸丑 (Gui Chou)
// 51: 甲寅 (Jia Yin)
// 52: 乙卯 (Yi Mao)
// 53: 丙辰 (Bing Chen)
// 54: 丁巳 (Ding Si)
// 55: 戊午 (Wu Wu)
// 56: 己未 (Ji Wei)
// 57: 庚申 (Geng Shen)
// 58: 辛酉 (Xin You)
// 59: 壬戌 (Ren Xu)
// 60: 癸亥 (Gui Hai)
```