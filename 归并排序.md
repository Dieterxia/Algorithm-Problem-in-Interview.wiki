**基本思想：** 归并排序是建立在归并操作上的一种有效的排序算法。该算法是采用分治法（Divide and Conquer）的一个非常典型的应用。将已有序的子序列合并，得到完全有序的序列；即先使每个子序列有序，再使子序列段间有序。若将两个有序表合并成一个有序表，称为2-路归并。 

**过程：**
1. 把长度为n的输入序列分成两个长度为n/2的子序列；
2. 对这两个子序列分别采用归并排序；
3. 将两个排序好的子序列合并成一个最终的排序序列。

**Java实现：**
```java
function mergeSort(arr) {
    var len = arr.length;
    if(len < 2) {
        return arr;
    }
    // 分成两组， 分别进行合并排序（递归），再合并
    var middle = Math.floor(len / 2),
        left = arr.slice(0, middle), //切片，0-middle的数组
        right = arr.slice(middle); // middle到最后元素的数组
    return merge(mergeSort(left), mergeSort(right));
}
 
function merge(left, right) {
    var result = [];
 
    // 合并排序，分别比较左右数组的第一个元素，然后后移。
    // 这里需要额外的储存空间
    while(left.length>0 && right.length>0) {
        if(left[0] <= right[0]) {
            result.push(left.shift());
        } else{
            result.push(right.shift());
        }
    }
 
    while(left.length)
        result.push(left.shift());
 
    while(right.length)
        result.push(right.shift());
 
    return result;
}
```
