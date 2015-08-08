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


