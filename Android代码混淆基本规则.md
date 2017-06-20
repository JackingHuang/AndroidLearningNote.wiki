 基本规则：
    -keep class  com.xxx.packge.** 表示在此包下的类名不被混淆，但不包括子包的类名；

    -keep class  com.xxx.packge.** 表示在此包及子包下的类名均不被混淆；
    -keep class  com.xxx.packge.* 或(**){*;} 表示在此包或（子包）下的类名、方法、属性等不会被混淆；
    -keep class  * extends com.packge.xxxclass 表示继承该类的类名不会被混淆；
    -keep class  * implement com.packge.xxxinterface表示实现该接口的类不会被混淆；
    -keep class com.packge.xxxclass 或（interface）表示该类或该接口不会被混淆；
    -keepclassmembers class com.packge.xxxclass{ public void fun();}表示该类中的方法不被混淆；
    -keep class **.R$* {*;}表示R下的资源不混淆；
    -keepclasseswithmembernames class *{native <method>}表示native方法不混淆；
    -keepclassmembers eum * { public static **[] values; public static ** valueOf(java.lang.String)}表示枚举不被混淆；
    -keep class * implements android.os.Parcelable { public static final android.os.Parcelable$Creator *;} 保留Parcelable序列化类不被混淆；
    -keepclassmembers class * implements java.io.Serializable {
    static final long serialVersionUID;
    private static final java.io.ObjectStreamField[] serialPersistentFields;
    !static !transient <fields>;
    !private <fields>;
    !private <methods>;
    private void writeObject(java.io.ObjectOutputStream);
    private void readObject(java.io.ObjectInputStream);
    java.lang.Object writeReplace();
    java.lang.Object readResolve();
}保留Serializable序列化的类不被混淆

    # webView处理，项目中没有使用到webView忽略即可
   -keepclassmembers class fqcn.of.javascript.interface.for.webview {
    public *;
}
   -keepclassmembers class * extends android.webkit.webViewClient {
    public void *(android.webkit.WebView, java.lang.String, android.graphics.Bitmap);
    public boolean *(android.webkit.WebView, java.lang.String);
}
    -keepclassmembers class * extends android.webkit.webViewClient {
    public void *(android.webkit.webView, jav.lang.String);
}

# 代码混淆压缩比，在0~7之间，默认为5，一般不做修改
-optimizationpasses 5

# 混合时不使用大小写混合，混合后的类名为小写
-dontusemixedcaseclassnames

# 指定不去忽略非公共库的类
-dontskipnonpubliclibraryclasses

# 这句话能够使我们的项目混淆后产生映射文件
# 包含有类名->混淆后类名的映射关系
-verbose

# 指定不去忽略非公共库的类成员
-dontskipnonpubliclibraryclassmembers

# 不做预校验，preverify是proguard的四个步骤之一，Android不需要preverify，去掉这一步能够加快混淆速度。
-dontpreverify

# 保留Annotation不混淆
-keepattributes *Annotation*,InnerClasses

# 避免混淆泛型
-keepattributes Signature

# 抛出异常时保留代码行号
-keepattributes SourceFile,LineNumberTable

# 指定混淆是采用的算法，后面的参数是一个过滤器
# 这个过滤器是谷歌推荐的算法，一般不做更改
-optimizations !code/simplification/cast,!field/*,!class/merging/*