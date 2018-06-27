## VS Code
- [vscode更新后不能用emmet语法写代码了？](https://segmentfault.com/q/1010000010693861/a-1020000010722615)  
`解决方案："emmet.triggerExpansionOnTab": true`
- [使用 VS Code 和 Chrome 实时预览 HTML](https://www.v2ex.com/t/447816)  
` 解决方案： VS Code 和 Chrome 都安装 Watch in Chrome 扩展 `


## Linux
- `df -h`：查看系统所在内存
- `fdisk -l`: 查看内存
- `grep`：全面搜索正则表达式并把行打印出来）是一种强大的文本搜索工具，它能使用正则表达式搜索文本，并把匹配的行打印出来。
  ```
#### grep 参数
- -a 不要忽略二进制数据。
- -A<显示列数> 除了显示符合范本样式的那一行之外，并显示该行之后的内容。
- -b 在显示符合范本样式的那一行之外，并显示该行之前的内容。
- -c 计算符合范本样式的列数。
- -C<显示列数>或-<显示列数>  除了显示符合范本样式的那一列之外，并显示该列之前后的内容。
- -d<进行动作> 当指定要查找的是目录而非文件时，必须使用这项参数，否则grep命令将回报信息并停止动作。
- -e<范本样式> 指定字符串作为查找文件内容的范本样式。
- -E 将范本样式为延伸的普通表示法来使用，意味着使用能使用扩展正则表达式。
- -f<范本文件> 指定范本文件，其内容有一个或多个范本样式，让grep查找符合范本条件的文件内容，格式为每一列的范本样式。
- -F 将范本样式视为固定字符串的列表。
- -G 将范本样式视为普通的表示法来使用。
- -h 在显示符合范本样式的那一列之前，不标示该列所属的文件名称。
- -H 在显示符合范本样式的那一列之前，标示该列的文件名称。
- -i 忽略字符大小写的差别。
- -l 列出文件内容符合指定的范本样式的文件名称。
- -L 列出文件内容不符合指定的范本样式的文件名称。
- -n 在显示符合范本样式的那一列之前，标示出该列的编号。
- -q 不显示任何信息。
- -R/-r 此参数的效果和指定“-d recurse”参数相同。
- -s 不显示错误信息。
- -v 反转查找。
- -w 只显示全字符合的列。
- -x 只显示全列符合的列。
- -y 此参数效果跟“-i”相同。
- -o 只输出文件中匹配到的部分。
  ```
- `rm` 删除
```
1. -f, --force    忽略不存在的文件，从不给出提示。
2. -i, --interactive 进行交互式删除
3. -r, -R, --recursive   指示rm将参数中列出的全部目录和子目录均递归地删除。
4. -v, --verbose    详细显示进行的步骤
5. --help     显示此帮助信息并退出
6. --version  输出版本信息并退出
示例：
1.强行删除file，系统不再提示 rm -f log1.log
2.将 test1子目录及子目录中所有档案删除  rm -r test1
3.将 test2 子目录及子目录中所有档案删除,并且不用一一确认   rm -rf  test2 
4.删除 test-a, test-b, test-c ，并且不用一一确认    rm -rf test-*
```
- `tar`  
```
1. 压缩
tar –cvf jpg.tar *.jpg     // 将目录里所有jpg文件打包成tar.jpg  
tar –czf jpg.tar.gz *.jpg  // 将目录里所有jpg文件打包成jpg.tar后，并且将其用gzip压缩，生成一个gzip压缩过的包，命名为jpg.tar.gz  
tar –cjf jpg.tar.bz2 *.jpg // 将目录里所有jpg文件打包成jpg.tar后，并且将其用bzip2压缩，生成一个bzip2压缩过的包，命名为jpg.tar.bz2  
tar –cZf jpg.tar.Z *.jpg   // 将目录里所有jpg文件打包成jpg.tar后，并且将其用compress压缩，生成一个umcompress压缩过的包，命名为jpg.tar.Z  
2. 解压
tar –xvf file.tar       // 解压 tar包  
tar -zxvf file.tar.gz    // 解压tar.gz  
tar -jxvf file.tar.bz2   // 解压 tar.bz2  
tar –Zxvf file.tar.Z    // 解压tar.Z  
```