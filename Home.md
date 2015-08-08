Welcome to the update_ltpcws_from_ltp wiki!

该项目用于从LTP主项目中“自动分离”出LTPCWS子项目。

这种自动分离还是有一定局限性的。目前需要手写一个subproject.d.json文件用来描述LTPCWS与LTP的依存关系。当然，在代码结构不大改的情况下，该文件是可以保持不变的。

一种比较理想的实现，是直接指定TLPCWS项目的main函数所在文件，通过分析头文件依赖得到完全无冗余的依赖关系。这是一种更加完善、更加理想的自动化实现。但是为简便，并没有采取这种方式。

Git的处理上也有一些问题。目前是通过shell脚本，直接调用系统的Git程序。这并不是一个稳妥的实现。通过调研，Git包含有plumbing（底层）和porcelain（高层）命令。底层命令状态更加可控，高层命令更加简单。这里相当于使用了高层命令。所以当Git操作出现错误时，只能选择退出。当然，从实际来看，这并没有什么太大的影响。

最后值得记录的是，git向github推送时，通常需要输入用户名密码，但是如果需要做一个全自动脚本，这个是不可接受的，那么应该怎么做呢。目前调研的结果有3种：1是在用户更目录写一个.netrc的文件，协商machine ， login ， passwd就好啦，权限设置600 ，以后提交任何仓库https（不带验证信息）都会默认使用这个配置。2是把用户验证信息写到remote的url中，具体就是https://username_or_organization:password@github.com/username_or_organization/repository.git 。3是使用自动输入工具expect（自动登陆工具），具体用法不知，并没有使用。
