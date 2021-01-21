##### [目录](#目录)  
1. [输入输出](#输入输出)  
2. [运算符](#运算符)  
3. [字符串](#字符串)  
4. [列表](#列表)  
5. [字典](#字典)  
6. [位运算](#位运算)  
7. [堆](#堆) 
8. [容器数据类型](#容器数据类型) 
9. [OpenCV](#opencV) 
10. [os.path](#os.path) 

## 输入输出
* [https://www.runoob.com/python3/python3-inputoutput.html](https://www.runoob.com/python3/python3-inputoutput.html)
* 输出: _print()_ 
  * [格式化输出](https://www.runoob.com/w3cnote/python3-print-func-b.html)
  * print(x) 自动换行，再加'\n'就是两行，不想换行则print(x, end='')
  * _str()_: 返回更适合人阅读的nice string。 _repr()_: 返回解释器易读的canonical strng, 同时会返回Python解析器能够识别的数据细节, 支持 
    eval(repr(object)) == object。
    1. _''.rjust(2)_ 将字符串靠右, 并在左边填充空格, 至少占2格 (ljust(), center() 分别靠左，中间)
    2. _'12'.zfill(5)_ 在数字的左边填充0 -> '00012'
    3. _str().format()_
       * '{}网址： "{}!"'.format('菜鸟', 'com') -> '菜鸟网址： "com!"'
       * '站点列表 {0}, {1}, 和 {other}'.format('G', 'R', other='T') -> '站点列表 G, R, 和 T'
       * !a (使用 ascii()), !s (使用 str()) 和 !r (使用 repr()) 可以用于在格式化某个值之前对其进行转化: e.g. '{!a}'.format(math.pi)
       * '{0:10} ==> {1:5d}'.format('name', 12) -> 第一个0：'name'靠左至少占10格，第二个1：12靠右至少占5格. {:2.3f} -> 保留三位小数，至少占两格
       * d = {'g': 1, 'r': 2, 't': 3}: 'r: {0[r]:d}; g: {0[g]:d}; t: {0[t]:d}'.format(d) = 'r: {r}; g: {g:d}; t: {t:d}'.format(**d) -> 'r: 2; g: 1; t: 3'

* 输入: _input()_


## 运算符
* [https://www.runoob.com/python3/python3-basic-operators.html](https://www.runoob.com/python3/python3-basic-operators.html)

## 字符串
* _ord()_ 返回单个字符的ascii值（0-255）或者unicode数值. 相反 _chr()_ 输入一个整数[0，255]返回其对应的ascii符号

## 列表
* 初始化创建：[0]\*2可以，但[[0]\*2]\*2不行每行的数组所对应的地址相同，得用[[0]\*2 for _ in range(2)]
* 添加：list.append()还是原来的地址。[] + []新地址放这个新list, 不改变原list.
* 赋值：a = b则指的是同一个地址。a = b.copy()或者b[:]则指向新地址。
* 所花时间：res=[].insert(0, v) return res > res=[].append(v) return res[::-1] > res=[].append(v) res.reverse() return res
* 排列：list.sort( key=None, reverse=False) 对列表进行排序升序。数字小或字母考前的在前。
  * reverse: True时，大的在前，降序
  * key为要比较的元素，(e.g. key=lambda x: x/(10**len(str(x))-1))。或者
```python
class cmp(str):
    def __lt__(self, other):
        return self+other < other+self
        
class Solution:
    def minNumber(self, nums: [int]) -> str:
        nums = sorted( [str(i) for i in nums] , key=cmp)
        return "".join(nums)

Or

class Solution:
    def minNumber(self, nums: List[int]) -> str:

        from functools import cmp_to_key
        
        def compare(a,b) : 
            return 1 if a+b > b+a else -1
        
        nums = sorted( [str(i) for i in nums] , key=cmp_to_key(compare)) 
        return "".join(nums)
```


## 字典
* dic.get(key, default=-1) 相比于dict[key]来说，不会报错
* 从Python 3.6开始，字典变成有顺序的了。([https://www.cnblogs.com/xieqiankun/p/python_dict.html](https://www.cnblogs.com/xieqiankun/p/python_dict.html))

## 位运算
* -x补码 即取反加1
* x & (−x) 只有x的二进制表示中的最低位的1的位置位1
* x & (x−1) 可以将x的二进制表示中的最低位的1置成0
* bin(x - 1).count("1"), 如果x只有一个bit为1，则可以确定它的位置
* 负数取反加1，python中int无限精度（和操作系统有关），相当于前面有无限个1需要进行操作n = n&0xffffffff（将其变为32位）。如果n>0x7fffffff为负数时，要将其还原至Python的存储格式：n = ~(n^0xffffffff)即将32位以上值取反。
* 异或: ^
  * [https://www.cnblogs.com/suoloveyou/archive/2012/04/25/2470292.html](https://www.cnblogs.com/suoloveyou/archive/2012/04/25/2470292.html)
  * 交换律：a^b=b^a
  * 结合律（即(a^b)^c == a^(b^c)）
  * 对于任何数x，都有x^x=0，x^0=x
  * 自反性 a xor b xor b = a xor 0 = a
  * 两变量互换：a=a^b, b=a^b, a=b^a

## 堆
* 数据结构堆（heap），是一种优先队列。优先队列让你能够以任意顺序添加对象，并随时（可能是在两次添加对象之间）找出（并删除）最小的元素
* 模块heapq (heap + queue), from heapq import *
  * heappush(heap, x) 将x压入堆中
  * heappop(heap) 从堆中弹出最小的元素
  * heapify(heap) 让列表具备堆特征, 根i比左节点2i和右节点2i+1小
  * heapreplace(heap, x)  弹出最小的元素，再将x压入，效率比分开操作高
  * heappushpop(heap, x) 先压入x排序，之后弹出最小元素，效率比分开操作高
  * nlargest(n, iter) 返回iter中n个最大的元素
  * nsmallest(n, iter) 返回iter中n个最小的元素

## 容器数据类型
* _collections_ 模块中的[容器类型](https://docs.python.org/zh-cn/3/library/collections.html?highlight=deque#module-collections)
* _deque_(double-ended queue双向队列) 类似列表(list)的容器，实现了在两端快速添加(append)和弹出(pop)

## OpenCV
* 在图片上叠加text
  * import cv2，cv2.putText(image, text, org, font, fontScale, color[, thickness[, lineType[,bottomLeftOrigin]]])
  * 也可以用PIL or Pillow，from PIL import ImageFont, ImageDraw, Image。和np.array之间转换。

## os.path
* os.path.dirname() 上一个包的路径
* os.path.dirname() 路径中最后一个的名字
* [遍历目录下所有文件](https://blog.csdn.net/lsq2902101015/article/details/51305825) os.walk()和os.listdir()
* split(), os.path.split()和os.path.splitext()函数：https://blog.csdn.net/zzc15806/article/details/81352742
* 文件是否存在：https://www.cnblogs.com/jhao/p/7243043.html 或者os.path.isdir(文件夹)
* os.makedirs(dirs) 创建文件夹





