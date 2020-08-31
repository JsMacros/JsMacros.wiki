# 1.2.3+

## getClass(String [, String]) *1.2.3+*
*Example:* `reflection.getClass("net.minecraft.client.MinecraftClient", "net.minecraft.class_310")`

## getDeclaredMethod(Class\<?>, String [, String], ...Class\<?>) *1.2.3+*
*Example:* `reflection.getDeclaredMethod(class, methodName, altMethodName, [params])`

## getDeclaredField(Class\<?>, String [, String]) *1.2.3+*
*Example:* `reflection.getDeclaredField(class, fieldName, altFieldName)`

## invokeMethod(Method, Object, ...Object) *1.2.3+*
*Example:* `reflection.invokeMethod(method, instance, [params])`

## loadJarFile(String) *1.2.6+*
*Example:* `reflection.loadJarFile(jarName)`

loads a jar file to be accessible with `getClass`, jar path is relative to the macro directory.