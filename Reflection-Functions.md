# 1.2.3+

## getClass(String [, String]) *1.2.3+*
*Example:* `reflection.getClass("net.minecraft.client.MinecraftClient", "net.minecraft.class_310")`

## getDeclaredMethod(Class\<?>, String [, String], ...Class\<?>) *1.2.3+*
*Example:* `reflection.getDeclaredMethod(class, methodName, altMethodName, [params])`

## getDeclaredField(Class\<?>, String [, String]) *1.2.3+*
*Example:* `reflection.getDeclaredField(class, fieldName, altFieldName)`

## invokeMethod(Method, Object, ...Object) *1.2.3+*
*Example:* `reflection.invokeMethod(method, instance, [params])`