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