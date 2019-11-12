
## Linux
- nohup 
```
// 后台执行下载任务
nohup wget http://www.baidu.com >log 2>&1 & 

ps -ef |grep wget

```

- cat
`cat xx.txt >> old.txt`  将文件追加到old.txt文件中
`cat xx.txt > old.txt ` xx.txt覆盖old.txt文件
- 查看当前目录大小 
`du -h --max-depth=1   这个参数就是目录层数的意思`

- 将/dev/sdb 挂载到 mnt
```
mount /dev/sdb /mnt
cp /mnt/bash.sh /etc/
umount /mnt
```
- ssh中好用的 上传下载文件（只支持文件）
```
安装 rz 和 sz  命令
# yum install lrzsz
# sz filename1 filename2   下载多文件
# sz dir/*     下载dir下的文件夹

# rz     上传
注意：单独用rz会有两个问题：上传中断、上传文件变化（md5不同），解决办法是上传是用rz -be，并且去掉弹出的对话框中“Upload files as ASCII”前的勾选。
-b binary 用binary的方式上传下载，不解释字符为ascii
-e 强制escape 所有控制字符，比如Ctrl+x，DEL等。
```

- cpu `mpstat` `yum install sysstat`  
- 带宽性能测试 `iperf`   `yum install iperf`  
- 网络丢包 `mtr`  `yum install mtr`  
- 做api响应时间测试 `httping`
  > 类似 ping , 但是走的 tcp 协议，而不是 icmp 协议，结果不明显，也没有趋势图，结果可读性差
- smokeping
  
- 修改服务器日期
  ```
  cp /usr/share/zoneinfo/Asia/Shanghai /etc/localtime
  hwclock
  ```
- `openvpn `
  ```
   openvpn --config xxx.ovpn ,执行这个openvpn 
   openvpn --config xxx.ovpn & ,在后台一直执行这个openvpn 
  ```
- `ps `命令能够给出当前系统中进程的快照。它能捕获系统在某一事件的进程状态
  ```
   ps ax :  a->all , x->显示没有控制终端的进程。
  ```
- `journalctl -b 0` 查看日志
- `df -h`：查看系统所在内存
- `fdisk -l`: 查看内存
- `grep`：全面搜索正则表达式并把行打印出来）是一种强大的文本搜索工具，它能使用正则表达式搜索文本，并把匹配的行打印出来。
  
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

- `scp`
  * 注意: 
   ```
   ipv6地址用方括号[]包起来
   ``` 
  
   ```
    服务器端口默认为22 ,若有改动 使用方法
    上传文件到服务器<ssh 同理> 
    scp -p <端口号>  /path/local_filename username@servername:/path   
   ```

```
1. 从服务器下载文件
  scp username@servername:/path/filename /tmp/local_destination
  例如scp codinglog@192.168.0.101:/home/kimi/test.txt  把192.168.0.101上的/home/kimi/test.txt
  的文件下载到 /tmp/local_destination
2. 上传本地文件到服务器
  scp /path/local_filename username@servername:/path  
  例如scp /var/www/test.php  codinglog@192.168.0.101:/var/www/  把本机/var/www/目录下的test.php文件
  上传到192.168.0.101这台服务器上的/var/www/目录中
  
3. 从服务器下载整个目录
      scp -r username@servername:remote_dir/ /tmp/local_dir 
    例如:scp -r codinglog@192.168.0.101 /home/kimi/test  /tmp/local_dir
  
4. 上传目录到服务器
      scp  -r /tmp/local_dir username@servername:remote_dir
      例如：
      scp -r test      codinglog@192.168.0.101:/var/www/   把当前目录下的test目录上传到服务器
      的/var/www/ 目录
```

- `crontab`
> 定时器任务
```
# .---------------- minute (0 - 59)  
# |  .------------- hour (0 - 23)  
# |  |  .---------- day of month (1 - 31)  
# |  |  |  .------- month (1 - 12) OR jan,feb,mar,apr ...  
# |  |  |  |  .---- day of week (0 - 6) (Sunday=0 or 7) OR sun,mon,tue,wed,thu,fri,sat  
# |  |  |  |  |  
# *  *  *  *  * user-name command to be executed  
从左至右，每个*分别代表分 时 日 月 周 最后为要执行的命令  

crontab -l: 查看任务列表
crontab -e: 可以写入定时任务 

日志目录: /var/spool/mail/<用户名称>

```
- crontab file > rc.local     重启之后写入定时任务中
