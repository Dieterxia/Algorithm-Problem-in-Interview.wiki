[[_TOC_]]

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

* 输入: 
  * input(): 读取单行输入，回车结束，不会读取最后的换行'\n'
  * import sys, sys.stdin.readline(): 读取单行输入，回车结束，会读取最后的换行'\n'，可以用strip()去掉末尾的换行符。
    ```python
    # 多行输入，可以用空换行结束或control+D结束(EOF)
    while True:
        line = sys.stdin.readline().strip() # strip()去掉换行符，不然空换行没用
        # 或者 line = input()可以用空换行结束（但control+D报错）
        if not line:
            break
            
    # input()可以用try catch用control+D结束
    while True:
        try:
            line = input()
        except:
            break
            
    # python3 不需要额外操作，可以做到control+D结束(EOF)
    for line in sys.stdin:
        a = line.split()
        print(int(a[0]) + int(a[1]))        
    ```
  * sys.stdin.readlines(): 多行读取，包括换行'\n'，保存为数组以换行符为界限，最后一行control+D结束不读取。
  * sys.stdin.read()：也是多行读取，输出为str，不读换行符，换行符直接起作用，control+D结束。
  * list(map(int,input().split()))将输入字符串转为int的数组

## 基本数据类型
* float('inf')可以表示无穷大

## 运算符
* [https://www.runoob.com/python3/python3-basic-operators.html](https://www.runoob.com/python3/python3-basic-operators.html)

## 字符串
* _ord()_ 返回单个字符的ascii值（0-255）或者unicode数值. 相反 _chr()_ 输入一个整数[0，255]返回其对应的ascii符号

## 列表
* 初始化创建：[0]\*2可以，但[[0]\*2]\*2不行每行的数组所对应的地址相同，得用[[0]\*2 for _ in range(2)]
* 添加：list.append()还是原来的地址。[] + []新地址放这个新list, 不改变原list.
* 赋值：a = b则指的是同一个地址。a = b.copy()或者b[:]则指向新地址。
* 索引：a[begin:ende:step], e.g. a[::2]从头到尾每隔一个取一点。二维数组a[1:3][1]是指1-3行中第一行的所有元素，需要改为[a[i][1] for i in range(1,3)]
* 倒序所花时间：res=[].insert(0, v) return res > res=[].append(v) return res[::-1] > res=[].append(v) res.reverse() return res
  reverse改变原数组不返回，[::-1]不改变原数组，返回倒序
* 打乱排序:
```python
import random
random.shuffle(list)
```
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
* for key in dic和for key in dic.keys()是一样的。想要排序keys可以：for key in sorted(dic, reverse=False):升序。当然也可以for key, val in dic.items():
* 遍历多个迭代器也可以for k, v in zip(keys, vals):

## 集合
* 集合（set）是一个无序的不重复元素序列。
* 可以用{x}或者set(iter)创建集合
* add(x)添加元素，remove(x)删除元素	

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
* os.path.dirname() 上一个文件夹的路径，去掉文件名
* [遍历目录下所有文件](https://blog.csdn.net/lsq2902101015/article/details/51305825) os.walk()和os.listdir()
* [地址分割](https://blog.csdn.net/zzc15806/article/details/81352742) split(), os.path.split()和os.path.splitext()函数
* [判断文件是否存在](https://www.cnblogs.com/jhao/p/7243043.html)或者os.path.isdir(文件夹)
* os.makedirs(dirs) 创建文件夹

## 数据存储和读取
* [python字典快速保存于读取(.txt)](https://blog.csdn.net/u012155582/article/details/78077180)
* numpy中的[savez()](https://blog.csdn.net/lilong117194/article/details/83589510)同时保存数组、字符串、字典数据
* [python读取和存储dict()与.json格式文件](https://blog.csdn.net/qq_23926575/article/details/76566209)
* [pandas](https://www.jianshu.com/p/de2fb449df54)
    * [read_csv()方法](https://www.cnblogs.com/traditional/p/12514914.html)

## 图形
* [画3d曲线曲面图](https://blog.csdn.net/qq5q13638/article/details/78398997)
* [读取,显示,保存图片](https://blog.csdn.net/u010472607/article/details/78855816)

## 函数
* [类中的@staticmethod@classmethod方法](https://zhuanlan.zhihu.com/p/28010894)
    * 不带装饰器的实例方法绑定实例对象
    * @classmethod 装饰的类方法 绑定类对象 不需创造实例
    * @staticmethod 装饰的静态方法 无绑定 和类外方法一样
* python3内部函数可以用 _nonlocal_ 定义外部函数的变量来访问并更改，不然只能访问。而像list, dict..之类的对象可以直接访问更改。对于内部函数的输入参数同样，变量的改变不会影响外部函数的值，但对象会。

## 正态分布
* 3个sigma标准差之外的概率小于0.1
* numpy.random.normal(loc=平均值, scale=标准差)
* 截断分布 from scipy.stats import truncnorm
  * sample = truncnorm.rvs(min, max, loc=, scale=, size=)
  * min和max是（上下限- mu) / sigma计算得来的
  * http://sofasofa.io/forum_main_post.php?postid=1004424
  * https://blog.csdn.net/CSDNBigBoy/article/details/97034126
  
## builtins内置函数eval()和exec()
* eval()计算数学表达式
* exec()能够动态地执行复杂的Python代码
  * https://segmentfault.com/a/1190000014581721
  
## argparse命令行选项、参数和子命令解析器
* 模块可以让人轻松编写用户友好的命令行接口。程序定义它需要的参数，然后 argparse 将弄清如何从 sys.argv 解析出那些参数。 argparse 模块还会自动生成帮助和使用手册，并在用户给程序传入无效参数时报出错误信息。
* 创建 ArgumentParser() 对象
* 调用 add_argument() 方法添加参数
* 使用 parse_args() 解析添加的参数
* sys.argv[0]来确定如何在帮助消息中显示程序名称. sys.argv[1:]是命令行输入的参数
* https://docs.python.org/zh-cn/3/library/argparse.html
* https://docs.python.org/zh-cn/3/howto/argparse.html

## tuple前加*
* unpack 输出里面的元素 
* a = (1, 2) b = [1, *a, 1] = [1, 1, 2, 1]

## 文献引用
<a id="ref-1"/>

- [1] [Pyhton3菜鸟教程](https://www.runoob.com/python3/python3-tutorial.html)


