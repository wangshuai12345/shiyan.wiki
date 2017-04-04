# 概要
http://images.cnitblog.com/blog/497634/201309/08221402-aa63b46891d0466a87e54411cd920237.jpg

1. Map是映射的接口，Map中存储的内容是键值对。
1. AbstractMap是继承Map的抽象类，它实现Map中的大部分Api.其他MAP的实现类可以通过继承AbstractMap来减少重复编码。

1. SortMap是继承MAP的接口，sortmap中的内容是排序键值对，排序的方法是通过比较器comparator.

1. NavigableMap是继承SortMap的接口，与sortmap相比，Navigablemap有一系列方法如获取大于等于某对象的键值对，等等。

1. TreeMap继承且实现navigablemap的接口，因此，TreeMap中的内容是有序的键值对，

1. HashMap继承AbstractMap,不保存次序。

1. Hashtable继承Dictinary，但也实现了map的接口，所以，Hashtable的内容也是不保证次序的，但和hashMap相比，Hashtable是线程安全，而且他也支持Emumeration去遍历

1. WeakHashMap继承AbatractMap是若键

# 了解接口和抽象类
* Map
* Map.Entry
* AbstractMap
* SortedMap
* NavigableMap
* Dictionary
## Map的API
* void clear()
* boolean containsKey(Object key)
* boolean containsValue(Object value)
* Set<Entry<K,V>> entrySet()
* boolean equals(Object key)
* V get(Object key)
* boolean isEmpty()
* Set<K> keySet()
* V remove(K key V value )
* void putAll(Map<? extends K,?extends V>map)
* int size()
* Collection<V> values()

## Map.Entry
Map.Entry是键值对，Map通过entrySet()获取Map.Entry的键值集合，从而通过该集合对键值的操作
boolean equals(Object object)
K getKey()
V getValue()
V setValue( V object)

## AbstractMap
AbstractMAP的定义如下：
***

public abstract class AbstractMap<K,V> implements Map<K,V> {}
AbstractMap类提供Map的接口骨干实现
*          abstract Set<Entry<K, V>>     entrySet()
*          void                 clear()
*          boolean              containsKey(Object key)
*          boolean              containsValue(Object value)
*          boolean              equals(Object object)
*          V                    get(Object key)
*          int                  hashCode()
*          boolean              isEmpty()
*          Set<K>               keySet()
*          V                    put(K key, V value)
*          void                 putAll(Map<? extends K, ? extends V> map)
*          V                    remove(Object key)
*          int                  size()
*          String               toString()
*          Collection<V>        values()
*          Object               clone()

## SortedMap

继承Map的Api
* abstract void                 clear()
* abstract boolean              containsKey(Object key)
* abstract boolean              containsValue(Object value)
* abstract Set<Entry<K, V>>     entrySet()
* abstract boolean              equals(Object object)
* abstract V                    get(Object key)
* abstract int                  hashCode()
* abstract boolean              isEmpty()
* abstract Set<K>               keySet()
* abstract V                    put(K key, V value)
* abstract void                 putAll(Map<? extends K, ? extends V> map)
* abstract V                    remove(Object key)
* abstract int                  size()
* abstract Collection<V>        values()

//SortedMap新增的API
* abstract Comparator<? super K>     comparator()
* abstract K                         firstKey()
* abstract SortedMap<K, V>           headMap(K endKey)
* abstract K                         lastKey()
* abstract SortedMap<K, V>           subMap(K startKey, K endKey)
* abstract SortedMap<K, V>           tailMap(K startKey)

## dIctionary</br>
Dictionary的定义如下：

public abstract class Dictionary<K,V> {}

*     abstract Enumeration<V>     elements()
*     abstract V                  get(Object key)
*     abstract boolean            isEmpty()
*     abstract Enumeration<K>     keys()
*     abstract V                  put(K key, V value)
*     abstract V                  remove(Object key)
*     abstract int                size()





