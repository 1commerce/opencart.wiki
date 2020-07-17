本代码库为opencart官方release的可部署版本
### 代码库使用
第一次使用
* `git clone https://github.com/1commerce/opencart.git` 获得完整代码库
* `git checkout <tag>` 获得特定版本

更新版本
* `git fetch` 
* `git checkout <tag>` 获得特定版本

_注意：用特定版本时，一定要用该版本最高版本号_

### NGINX配置注意
root 要设为 `upload` 文件夹

### 代码库维护
* 官方出新版本后，直接下载覆盖后commit，添加版本号为tag，如 `v3.0.3.3`
* 提交新版本后，注意对比新版本是否将以前的bug修复，如果没有，注意把之前的变更添加进来，并提交新的版本
* 如官方版本有bug，修复提交后，增加tag，名称为版本号加a、b、c，如 `v3.0.3.3b`。提交的comment需说明修改的bug
* 不要添加任何新功能，新功能通过vqmod实现
