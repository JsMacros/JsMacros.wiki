# 1.2.3+

## getClass(String [, String]) *1.2.3+*
*Example:* `reflection.getClass("net.minecraft.client.MinecraftClient", "net.minecraft.class_310")`

returns a [java.lang.Class](https://docs.oracle.com/javase/8/docs/api/java/lang/Class.html)

## getDeclaredMethod(Class\<?>, String [, String], ...Class\<?>) *1.2.3+*
*Example:* `reflection.getDeclaredMethod(class, methodName, altMethodName, [params])`

returns a [java.lang.reflect.Method](https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/Method.html)

## getDeclaredField(Class\<?>, String [, String]) *1.2.3+*
*Example:* `reflection.getDeclaredField(class, fieldName, altFieldName)`

returns a [java.lang.reflect.Field](https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/Field.html)

## invokeMethod(Method, Object, ...Object) *1.2.3+*
*Example:* `reflection.invokeMethod(method, instance, [params])`

Invokes the method, this is mainly here because python had issues where all numbers would get converted to `long`s.
I'd actually suggest not using this unless you're using python or have issues with invoking the other way.

## loadJarFile(String) *1.2.6+*
*Example:* `reflection.loadJarFile(jarName)`

loads a jar file to be accessible with `getClass`, jar path is relative to the macro directory.