## aligned_union in c++11
c++11中新增了很多用于控制内存分配与对齐的机制，其中包括aligned_union，相关定义如下：

```
header：<type_traits>
template< std::size_t Len, class... Types >
struct aligned_union;      // (since C++11)
```
Provides the member typedef type, which is a POD type of a size and alignment suitable for use as uninitialized storage for an object of any of the types listed in Types. The size of the storage is at least Len. std::aligned_union also determines the strictest (largest) alignment requirement among all Types and makes it available as the constant alignment_value.
If sizeof...(Types) == 0, the behavior is undefined.

#### Member types
```
Name	Definition
type	the POD type suitable for storage of any type from Types
```

#### Possible implementation
```
#include <algorithm>
template <std::size_t Len, class... Types>
struct aligned_union
{
    static constexpr std::size_t alignment_value = std::max({alignof(Types)...});
 
    struct type
    {
      alignas(alignment_value) char _s[std::max({Len, sizeof(Types)...})];
    };
};
```

## 使用场景
如上所述，该结构主要用于为分配空间，分配的空间可以满足参数所列的所有类型的对齐要求，可以配合placement new来使用：先用aligned_union获取存储空间，再用placement new在该空间上构造对象。
最近在移植libtorrent的DHT代码时，其中就有多处用到此结构，其中之一即上述场景；另一处是使用aligned_union获取所需空间大小，然后使用boost::pool来做内存和空间管理。
伪代码如下
``` c++
class xxx {
	aligned_union<1, A, B, C>::type data;

	void construct(type, value) 
	{
		switch(type)
		{
			case A: new (&data) A(value); break;
			case B: new (&data) B(value); break;
			case C: new (&data) C(value); break;
		}
	}	
	...
}
```

## 在C++99中的类似实现
由于目前产品代码开发环境不支持C++11，所以移植代码时需要找到其他方法实现类似功能，主要是要保证两个方面，一是获取内存的大小合适，足以容纳指定类型中的任何一种；二是满足各个类型的对齐要求。

#### 获取合适大小
其实就是获取指定类中最大的类所需要的空间大小，伪代码如下
``` c++
// in .h
class xxx {
public:
	static size_t get_storage_size()
	{
		size_t szs[] = { 1, sizeof(A), sizeof(B), sizeof(C) };
		return *max_element(szs, szs + sizeof(szs) / sizeof(szs[0]));
	}
	
private:
	static const size_t m_storage_size;
}

// in .cpp
const xxx::m_storage_size = xxx::get_storage_size();
```

#### 保证合适的内存对齐
C++规范保证了通过new或者new []返回的指针符合最严格的对齐要求，这样可以保证指针强制转换为任意类对象的指针时均能保证合适的对齐。
我们可以利用上述规则使用使用使用new []来获取需要的存储空间，伪代码如下
``` c++
class xxx {
public:
	xxx() { init_storage(); }

	void construct(type, value) 
	{
		switch(type)
		{
			case A: new (data) A(value); break;
			case B: new (data) B(value); break;
			case C: new (data) C(value); break;
		}
	}

private:
	init_storage() { m_pdata.reset(data = new uint8_t[m_storage_size]); }

	uint8_t* data;
	boost::scope_array<uint8_t> m_pdata;  // to release data when destroyed
}
```

也可以用vector来提供内存空间，伪代码如下：
``` c++
class xxx {
public:
	xxx() { init_storage(); }

	void construct(type, value) { ... }

private:
	init_storage() { m_storage.reserve(m_storage_size); data = m_storage.data(); }

	uint8_t* data;
	vector<uint8_t> m_storage;
}
```

**注意**：
* 栈上分配的空间没有相应的对齐保障，因此在栈空间上使用placement new时需要考虑对齐问题；
* placement new如果不对齐，其行为是未定义的！具体情况与CPU架构等相关，在x86上可能就是性能差，在某些CPU架构下甚至可能无法运行。