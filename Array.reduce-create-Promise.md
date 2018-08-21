```js

let delayTime = (time) => {
    console.log(time);
    return new Promise((resolve => {
        setTimeout(resolve, time * 1000);
    }));
};

[1, 1, 1, 1].reduce(async (pre, cur) => {
    await pre;
    return delayTime(cur);
}, Promise.resolve());

[1, 1, 1, 1].reduce((pre, cur) => {
    return pre.then(() => delayTime(cur));
}, Promise.resolve());

```