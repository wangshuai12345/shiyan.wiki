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

HashMap的数据存储数组
static class Entry<K,V> implements Map.Entry<K,V> {
    final K key;
    V value;
    // 指向下一个节点
    Entry<K,V> next;
    final int hash;

    // 构造函数。
    // 输入参数包括"哈希值(h)", "键(k)", "值(v)", "下一节点(n)"
    Entry(int h, K k, V v, Entry<K,V> n) {
        value = v;
        next = n;
        key = k;
        hash = h;
    }

    public final K getKey() {
        return key;
    }

    public final V getValue() {
        return value;
    }

    public final V setValue(V newValue) {
        V oldValue = value;
        value = newValue;
        return oldValue;
    }

    // 判断两个Entry是否相等
    // 若两个Entry的“key”和“value”都相等，则返回true。
    // 否则，返回false
    public final boolean equals(Object o) {
        if (!(o instanceof Map.Entry))
            return false;
        Map.Entry e = (Map.Entry)o;
        Object k1 = getKey();
        Object k2 = e.getKey();
        if (k1 == k2 || (k1 != null && k1.equals(k2))) {
            Object v1 = getValue();
            Object v2 = e.getValue();
            if (v1 == v2 || (v1 != null && v1.equals(v2)))
                return true;
        }
        return false;
    }

    // 实现hashCode()
    public final int hashCode() {
        return (key==null   ? 0 : key.hashCode()) ^
               (value==null ? 0 : value.hashCode());
    }

    public final String toString() {
        return getKey() + "=" + getValue();
    }

    // 当向HashMap中添加元素时，绘调用recordAccess()。
    // 这里不做任何处理
    void recordAccess(HashMap<K,V> m) {
    }

    // 当从HashMap中删除元素时，绘调用recordRemoval()。
    // 这里不做任何处理
    void recordRemoval(HashMap<K,V> m) {
    }
}
