### 参考
+


### コンテナからラムダ式を使って最も値の低い要素を取得する  
```
#include<algorithm>
auto iter = std::min_element(container.begin(), container.end() 
                             [](auto& elem1, auto& elem2) 
{
    return elem1->member < elem2->member;
});
```