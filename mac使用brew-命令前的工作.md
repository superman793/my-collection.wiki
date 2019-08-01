安装ant最简单的方法就是通过brew。步骤如下：
*  安装brew（如果已经安装可以跳过这步）
ruby -e "$(curl -fsSL https://raw.github.com/mxcl/homebrew/go/install)"
*  更新brew数据库为最新。
Brew update
 * 安装ant
brew install ant
* （安装后可以通过ant –version来检查安装的版本）

* PS: 如果在前面安装brew出错，可以通过下面这条语句先把brew卸载再重新安装。
rm -rf /usr/local/Cellar /usr/local/.git && brew cleanup