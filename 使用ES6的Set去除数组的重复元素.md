方法一
Array.from()方法可以将Set结构转化为数组结构

function dedupe(array) {
    return Array.from(new Set(array));
}

dedupe([1,2,3,3]);

方法二
扩展运算符（…）内部使用for…of循环

let arr = [1,2,3,3];
let unique = [...new Set(arr)];
