### 陌生的内置函数
- array_filter() 
```
$arr = ['a' => 1, 'b' => 2, 'c' => 3, 'd' => 4];

var_dump(array_filter($arr, function($k) {
    return $k == 2;
}));
输出
array(1) {
  ["b"]=>
  int(2)
}
```
- 