**基本思想：** 基数排序是按照低位(个位)先排序，然后收集；再按照高位(十位)排序，然后再收集；依次类推，直到最高位。有时候有些属性是有优先级顺序的，先按低优先级排序，再按高优先级排序。最后的次序就是高优先级高的在前，高优先级相同的低优先级高的在前。

**过程：**
1. 取得数组中的最大数，并取得位数；
2. arr为原始数组，从最低位开始取每个位组成radix数组；
3. 对radix进行计数排序（利用计数排序适用于小范围数的特点）

**Java实现：**
```java
var counter = [];
function radixSort(arr, maxDigit) {
    var mod = 10;
    var dev = 1;
    // maxDigit最大位数，分别进行个位，十位，百位...10^maxDigit的排序
    for(var i = 0; i < maxDigit; i++, dev *= 10, mod *= 10) {
        // 按i位的数字，将所有元素导入对应的counter数组内
        for(var j = 0; j < arr.length; j++) {
            var bucket = parseInt((arr[j] % mod) / dev); //得到i位上的数
            if(counter[bucket]==null) {
                counter[bucket] = [];
            }
            counter[bucket].push(arr[j]);
        }
        var pos = 0;
        // 按i位数字排好导入arr。越后面的位数，优先级越高。
        for(var j = 0; j < counter.length; j++) {
            var value = null;
            if(counter[j]!=null) {
                while((value = counter[j].shift()) != null) {
                      arr[pos++] = value;
                }
          }
        }
    }
    return arr;
}
```

**分析：** 基数排序基于分别排序，分别收集，所以是稳定的。但基数排序的性能比桶排序要略差，每一次按位数分配都需要O(n)的时间复杂度，而且分配之后得到新的关键字序列又需要O(n)的时间复杂度。假如待排数据可以分为d位，则基数排序的时间复杂度将是O(d*2n) ，当然d要远远小于n，因此基本上还是线性级别的。基数排序的空间复杂度为O(n+k)，其中k为位数。一般来说n>>k，因此额外空间需要大概n个左右。