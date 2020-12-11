定义：
```
public class ListNode {
     int val;
     ListNode next;
     ListNode(int x) { val = x; }

调用:
ListNode head;
head.val;
head.next;
```
常用算法：
```
倒数K开始
双指针:fast从head开始，一个从head+K开始，fast到了，返回slow
```