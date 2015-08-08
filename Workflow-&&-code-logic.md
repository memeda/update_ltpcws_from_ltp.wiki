# Workflow

1. 构建本地仓库
  
  构建本地LTP与LTPCWS仓库。

2. 本地增量更新 
  
  根据LTP仓库中的依存描述文件和LTPCWS中的keep_stable文件，完成LTPCWS本地仓库更新

3. 更新远端 

  使用shell脚本调用Git，commit更新到远端仓库

# document hierarchy
|document path| description |
|-------------|-------------|
|./workflow.sh|工作流串接脚本    |
|./repo_config.sh |与仓库相关的配置文件 |
|./git_handler.sh |调用git操作的脚本|
|./sync_project.py|本地更新脚本|

# code logic

![update ltpcws from ltp workflow sketch](https://github.com/memeda/update_ltpcws_from_ltp/img/update_ltpcws_from_ltp_workflow_sketch.jpg)

1. ./repo_config

    定义了本地仓库的地址`LTP_REPO_PATH` , `LTPCWS_REPO_PATH` . 这个地址下，可以是空目录，也可以指向仓库。
    定义远程仓库的地址，`LTP_REPO_URL` , `LTPCWS_REPO_URL` . 当`LTP_REPO_PATH`指向的本地库为空时，将会从`LTP_REPO_URL`中`clone`到    `LTP_REPO_PATH`；若`LTP_REPO_PATH`指向了已有仓库，将会将该仓库的`origin`地址与该`LTP_REPO_URL`做比较，若不相同则将退出。LTPCWS的逻辑相同，此外LTPCWS的`commit`也会提交到`LTPCWS_REPO_URL`指向的远端。

    定义`LTP_REPO_UPSTREAM_URL`,当`LTP_REPO_URL`指向的是一个`fork`库，则会向该仓库添加`upstream`源，然后将该`fork`源与远端`upstream`源同步（`fetch && merge`）。通常来说，`merge`不会有冲突。如果有冲突，将会退出。同样定义了`LTPCWS_REPO_UPSTREAM_URL` ， 但该地址未被使用。目前不会向`upstream`源做任何操作。

    上述操作逻辑在`workflow.sh`中实现。

    定义更新脚本需要的描述文件，`LTP_SUBPROJECT_DEPENDENCY_PATH` 和 `LTPCWS_KEEP_STABLE_PATH` 。 这在后续更新逻辑中会详细说明。

    定义用于GITHUB验证的`GITHUB_NAME` , `GITHUB_PASSWD` . `GITHUB_NAME`是必须要设置的，这是为了兼容git 1.7版本——该版本需要在url中指定用户名。如果设置了`GITHUB_PASSWD` ， 则后续push操作不再需要输入密码；如果为空，则git会在需要输入密码时提示输入。该验证信息将被设置到`LTP_REPO_URL`和`LTPCWS_REPO_URL`中。

2. ./git_handler.sh

    一系列Git操作。

    主要有：
   
        function clone_repository(repo_url , repo_path) # git clone repo_url repo_path 
        function pull_repository(repo_path) # git pull origin master

        function sync_to_upstream(repo_path , upstream_url) 
        # 将repo_path指向仓库与upstream_url同步。主要操作： git remote add upstream upstream_url 
        # git pull upstream master && git checkout master && git merge upstream/master

        function push_repository(repo_path) # git push origin master

        function init_repository(repo_path , repo_url)
       # 如果repo_path指向的地址有仓库：如果仓库origin地址与repo_url相同，说明init已经完成，正常返回；如果地址不同，说明指向的是其他库，会直接退出。
       # 如果repo_path不指向仓库，则调用clone_repository 

       function sync_repository(repo_path , repo_upstream_url) 
       # 更新repo_path指向的仓库——如果repo_path的origin地址与repo_upstream_url相同，直接调用pull_repository , 否则调用sync_to_upstream

    上述函数遇到git 操作不成功时，会直接退出程序。

    此外，还有函数：

        function logging_error(err_msg) # logging 
        function set_path_to_root() # cd root_path ，这是因为很多操作会改变路径上下文。用该函数设置为程序根目录（起始路径）

  
3. ./sync_project.py

    主要完成了从LTP到LTPCWS的本地代码更新。

    该脚本会读两个文件，即`repo_config.sh`中定义的`LTP_SUBPROJECT_DEPENDENCY_PATH` 和 `LTPCWS_KEEP_STABLE_PATH` ，同时传给它`LTP_REPO_PATH` , `LTPCWS_REPO_PATH` 。

    脚本首先读`LTP_SUBPROJECT_DEPENDENCY_PATH` ， 该路径指向的文件是一个`JSON`格式的文件，该文件的具体格式、含义已经在文件中说明。以下也会贴出，作为附录。该文件定义了`LTPCWS在LTP`项目中依赖的文件或文件夹。更准确的定义，应该是描述了上次更新的LTPCWS与该版本LTPCWS间的增量（差异）。这是一种理想情况，因为定义增量能够减少复制。当然也可以从0定义增量，即完整的描述LTPCWS对LTP的依赖。然后程序会读取`LTPCWS_KEEP_STABLE_PATH` ， 该文件描述了一些LTPCWS中应该被保持不变的文件（**！注意，这句话更准确的描述是，如果该文件不在`LTP_SUBPROJECT_DEPENDENCY_PATH`被提及，又不在`LTPCWS_KEEP_STABLE_PATH`，那么该文件就会被当作增量中应该被删去的文件。**对于一些文件，如README.md，.gitignore等，不应该从LTP项目继承，而应该保持独立，故其不会在`LTP_SUBPROJECT_DEPENDENCY_PATH`中出现，为了防止该文件被当作冗余文件删除，将其加入到`LTPCWS_KEEP_STABLE_PATH`中即可。）该文件格式非常简单，每行一个路径即可，路径是以LTPCWS_REPO_PATH为基础的相对路径。

    具体的更新逻辑：从`LTP_SUBPROJECT_DEPENDENCY_PATH`中读取LTP到LTPCWS的变更，然后做复制操作。同时建立一个虚拟文件层次关系，记为`VDH`；读取`LTPCWS_KEEP_STABLE_PATH`，建立一个虚拟文件层次关系，记为`KEEP_VDH` ； 现在开始，以`LTPCWS_REPO_PATH`，即仓库根目录开始遍历，如果该文件（夹）不在`VDH`，且不在`KEEP_VDH`中，则删除！否则，如果在VDH中且是文件夹，则递归遍历该文件夹。直到遍历完成；上述完成了新文件复制和冗余文件删除，在此基础上更新`CMakelists.txt`文件——具体逻辑是：删除会导致编译退出的操作。经过不完全观察，会导致CMake异常退出的便是使用`add_subdirectory(dir)`操作添加了一个不存在的dir路径（应该LTPCWS是LTP的一个子集，故从LTP拷贝过来的`CMakelists.txt`包含这样的问题）。故这里只需用正则匹配该文件夹dir，然后检查是否存在，如果不存在则删去此行即可。

    脚本输出即是更新完成的LTPCWS本地项目。

4. ./workflow.sh

    包含函数：

        function ready_all_repositories() #完成构建本地仓库的逻辑。具体逻辑见repo_config.sh中的描述。
        sync_dependency_repositories(src_repo_path , dst_repo_path , dep_file , keep_stable_file) # 调用sync_project.py
        commit_and_push_repository_update(repo_path)
        # 将更新后的本地LTPCWS项目做commit操作后推到远端LTPCWS_REPO_URL指向的地址。
        # 包含如下git操作
        # git add -A ./ && commit_info=`git status` && git commit -m commit_info
 

#附录

###  LTP_SUBPROJECT_DEPENDENCY_PATH 文件

    ```JSON
    {
    "Attention": "JSON format is strict . so it will be fine to use command : `cat subporject.d.josn | python -mjson.tool` to check if it is vlaid",
    "description": "This File is builded for describe the subporject dependency , including segmentor , postag , ner , parser and so on . currently it just list the segmentor dependency .",
    "format_intro": [
        " 1. Every subproject dependency is described in a single json object in 'subproject' list ",
        " 2. Every subporject includes some descriptions , every description like this : ",
        " {                                                                                         ",
        "     'type' : ['dir'|'file'|'cmakelists'] , this indicate the object type ",
        "     'path' : 'path/to/object/' , relative to the root project.                             ",
        "     'change_state' : ['NO_CHANGE'|'MODIFIED'|'ADD'|'SYNC'] , SYNC only for cmakelists , means to sync this file for ",
        "                       the current project according to dir and files of the corresponding dir "
    ],
    "subproject": {
        "segmentor": [
            {
                "change_state": "NO_CHANGE",
                "path": [
                    "thirdparty/boost",
                    "thirdparty/tinythreadpp"
                ],
                "type": "dir"
            },
            {
                "change_state": "MODIFIED",
                "path": "thirdparty/boost/libs/",
                "type": "dir"
            },
            {
                "change_state": "MODIFIED",
                "path": [
                    "src/segmentor",
                    "src/framework",
                    "src/utils"
                ],
                "type": "dir"
            },
            {
                "change_state": "ADD",
                "path": "src/config.h",
                "type": "file"
            },
            {
                "change_state": "SYNC",
                "path": [
                    "CMakeLists.txt"
                ],
                "type": "cmakelists"
            },
            {
                    "change_state": "SYNC",
                    "path": [
                        "src/CMakeLists.txt",
                        "CMakeLists.txt",
                        "thirdparty/CMakeLists.txt"
                    ],
                    "type": "cmakelists"
                }
            ]
        }
    }


