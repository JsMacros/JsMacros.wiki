# 1.2.5+
This Library is re-implemented in every language to make the language's functions into consumers and to make them compatible with each language's threading rule set, and to turn the languages implementations of functions into consumers:
* `js` can only run one consumer at a time.
* `JEP` must all be run on JEP's main thread. 
* `jython` and `lua` don't have any restrictions.

## toConsumer(Object) *1.2.5+*
*Example:* `consumer.toConsumer((e) => chat.log(e))`

## toBiConsumer(Object, Object) *1.2.5+*
*Example:* `consumer.toBiConsumer((e, i) => chat.log(e))`

#
# JEP ONLY

## stop() *JEP version: 1.0.1+*
stops the current `JEP` interpreter instance early.
for more info see the [JEP readme](https://github.com/wagyourtail/JsMacros-jep#101).
