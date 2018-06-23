Thanks to Javascript type coercion, if you need a `0` you can often get away with `false` instead.

```js
k=i<5?0:2*i   // BEFORE
k=i>4&&2*i
```

Doing the same trick with `||` is slightly different because `true` acts like a `1`.

```js
k=i<8?1:2*i   // BEFORE
k=i<8||2*i
```

Similarly, `true` can act like a `1` for multiplication

```js
k=50+(i>5?20:0)   // BEFORE
k=50+(i>5)*20
```

----

Square followed by square-root is the same as `Math.abs()`

```js
x=Math.abs(p)
x=(p**2)**.5
```

This is not always a saving.  If you were using that expression inline, and find you need brackets around the expression, then `Math.abs(...)` will be shorter!