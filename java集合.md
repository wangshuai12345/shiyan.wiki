# 概要
http://images.cnitblog.com/blog/497634/201309/08221402-aa63b46891d0466a87e54411cd920237.jpg

Map是映射的接口，Map中存储的内容是键值对。
AbstractMap是继承Map的抽象类，它实现Map中的大部分Api.其他MAP的实现类可以通过继承AbstractMap来减少重复编码。

SortMap是继承MAP的接口，sortmap中的内容是排序键值对，排序的方法是通过比较器comparator.

NavigableMap是继承SortMap的接口，与sortmap相比，Navigablemap有一系列方法如获取大于等于某对象的键值对，等等。

TreeMap继承且实现navigablemap的接口，因此，TreeMap中的内容是有序的键值对，

HashMap继承AbstractMap,不保存次序。

Hashtable继承Dictinary，但也实现了map的接口，所以，Hashtable的内容也是不保证次序的，但和hashMap相比，Hashtable是线程安全，而且他也支持Emumeration去遍历

WeakHashMap继承AbatractMap是若键












