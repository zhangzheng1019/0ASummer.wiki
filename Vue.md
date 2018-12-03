- elementUI 校验数字,会报错 `xxx is not string`  
   解决方法: (https://github.com/ElemeFE/element/issues/4338)
  ```
   xxx:[{
        required: true,
         type: 'number',
         message: '请输入xxx个数',
         triggle: 'blur'
    }]
  ```
- 减少加载时间(https://juejin.im/post/5a337a1f6fb9a0452b4949e0)
- npm run build 减少构建时间优化(http://www.hangge.com/blog/cache/detail_2105.html)