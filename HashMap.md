# HashMap简介
HashMap是一个散列表，它存储的键值对。</br>
HashMap继承AbstractMap，实现了Map,Cloneable,java,io,Serializable接口</br>
HashMap的实现不是同步的，这意味着它不是线程同步的，它的Key,values都可以是null。HashMap的映射不是有序的
## hashMap的api
1. 1. 1. 1. 1. 1. void                 clear()
1. 1. 1. 1. 1. 1. Object               clone()
1. 1. 1. 1. 1. 1. boolean              containsKey(Object key)
1. 1. 1. 1. 1. 1. boolean              containsValue(Object value)
1. 1. 1. 1. 1. 1. Set<Entry<K, V>>     entrySet()
1. 1. 1. 1. 1. 1. V                    get(Object key)
1. 1. 1. 1. 1. 1. boolean              isEmpty()
1. 1. 1. 1. 1. 1. Set<K>               keySet()
1. 1. 1. 1. 1. 1. V                    put(K key, V value)
1. 1. 1. 1. 1. 1. void                 putAll(Map<? extends K, ? extends V> map)
1. 1. 1. 1. 1. 1. V                    remove(Object key)
1. 1. 1. 1. 1. 1. int                  size()
1. 1. 1. 1. 1. 1. Collection<V>        values()

HashMap继承与AbstractMap类，实现了Map接口
HashMap有几个重要的成员
table是一个Entry[] 数组类型 哈希表中的键值对，都是存储在Entry数组中的
size是HashMap的大小，他是HashMap保存的键值对数量。
threhold是Hashmap的阈值，用于判断是否需要调整
loadFactor就是加载因子
modCount是用来实现fail-fast机制的


