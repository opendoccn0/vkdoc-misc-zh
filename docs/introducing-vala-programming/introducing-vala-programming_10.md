# 与其简单打印输出，我们可以在此添加代码以进一步检查 `Linux.InotifyEvent` 内核结构。这将向我们展示程序被调用的确切原因。不过在本例中，我们只希望程序返回正返回码 `0`：

```
1   ~Watcher()
2   {
3       if ( _watch != 0 )
4       {
5           Source.remove( _watch );
6       }
7       if ( _fd != -1 )
8       {
9           Posix.close( _fd );
10       }
11   }
```

虽然在本示例中并非绝对必要（因为进程退出时内核会清理所有资源），但养成清理资源的习惯总是好的。在本例中，我们从主循环中移除 `GLib.Source` 并 `close()` 文件描述符：

```
1   int main( string[] args )
2   {
3       var watcher = new Watcher( "/tmp/foo.txt", Linux.InotifyMaskFlags. ACCESS );
4       var loop = new MainLoop();
5       loop.run();
6       return 0;
7   }
```

`main()` 函数为文件 `/tmp/foo.txt` 创建了一个 `Watcher`，然后实例化一个 `GLib.MainLoop` 并运行它。

要查看此程序的工作方式，你需要两个命令行终端。在一个终端中，创建要监视的文件，然后执行我们的示例：

```
1   $ echo "这是 foo.txt 的内容" > /tmp/foo.txt
2   $ vala --pkg=linux inotifyWatcher.watcher
3   正在监视 /tmp/foo.txt...
```

在另一个终端中，通过读取被监视文件的内容来触发 inotify 监视器：

```
1   $ cat /tmp/foo.txt
2   这是 foo.txt 的内容
```

如果一切正常，第一个终端现在应显示：

```
1   $ vala --pkg=linux inotifyWatcher.watcher
2   正在监视 /tmp/foo.txt...
3   BOOM!
```

## 总结

我们介绍了平台特定的 `linux.vapi`，它包含了 Linux 操作系统各种底层功能的绑定。作为示例，我们展示了一个文件监视器，它利用 Linux inotify 子系统实现了对文件访问的监控。

