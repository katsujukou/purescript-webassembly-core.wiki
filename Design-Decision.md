# Numeric type
webassemblyの数値型 = i32, i64, f32, f64 の４種類。

素直に表現できるのは f64, i32

  <- JavaScriptのNumber型は６４ビット浮動小数点だから）

＊「素直に表現できる」とは、PureScriptのPrimで定義されるNumber、Intに対するNewtypeで表せるということ

```purs
newtype I32 = I32 Int
newtype F64 = F64 Number 
```