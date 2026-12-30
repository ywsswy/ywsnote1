node依赖的glibc >=2.28。如果机器版本低，或者就算够但是可能需要attach到容器里运行，容器里可能版本低，所以干脆统一用下面的方法
https://code.visualstudio.com/docs/remote/faq#_can-i-run-vs-code-server-on-older-linux-distributions

1）安装crosstool-NG、patchelf、libstdc++-static
2）配置(文件名要改成.config)：https://raw.githubusercontent.com/microsoft/vscode-linux-build-agent/refs/heads/main/x86_64-gcc-8.5.0-glibc-2.28.config
3）menuconfig修改配置：
Paths and misc options  --->
- 允许root构建：
  [*] Try features marked as EXPERIMENTAL
  [*] Allow building as root user (READ HELP!)
  [*] Are you sure?
- 使用wget下载避免curl版本过低：
  Download agent(wget)
4）unset LD_LIBRARY_PATH && ct-ng build  # 最终会生成x86_64-linux-gnu目录（里面有高版本的glibc）
5）配置~/.bashrc：

```
export VSCODE_SERVER_PATCHELF_PATH="/usr/bin/patchelf"
export VSCODE_SERVER_CUSTOM_GLIBC_PATH="<path_to_x86_64-linux-gnu>/x86_64-linux-gnu/sysroot/lib"
export VSCODE_SERVER_CUSTOM_GLIBC_LINKER="<path_to_x86_64-linux-gnu>/x86_64-linux-gnu/sysroot/lib/ld-linux-x86-64.so.2"
```


然后vscode-ssh（普通连接，而不是容器）上服务器上，vscode自己应该就会自动执行patchelf了

ssh 宿主机使用的是/root/.vscode-server/cli/servers/Stable-<commit>/server/node
ssh attach容器使用的是/root/.vscode-server/bin/<commit>/node

判断是否成功patchelf成功：
ldd node程序，能看到libc.so => 新目录而不是系统目录，就说明成功了；


普通ssh成功后，再试ssh-容器
- 如果有报错的vscode脚本（check-requirements.sh），就在里面加上source ~/.bashrc（因为vscode是以非交互式的非登陆shell形式起来的）
- 如果还是有报错，可能是使用的/root/.vscode-server/bin/<commit_id>目录没有patch，这时候直接暴力rm -rf然后把/root/.vscode-server/cli/servers/Stable-<commit_id>/server软链接过来
- 连接成功后，如果使用copilot报错，可能是还有三个elf没有被patchelf，可以运行下面脚本：

```
S=/root/.vscode-server/cli/servers/Stable-<commitid>/server
L=<path_to_x86_64-linux-gnu>/x86_64-linux-gnu/sysroot/lib

patchelf --set-rpath "$L" "$S/bin/copilot-shim/copilot" && patchelf --set-interpreter "$L/ld-linux-x86-64.so.2" "$S/bin/copilot-shim/copilot"
patchelf --set-rpath "$L" "$S/node_modules/@microsoft/copilot-sdk-linux-x64/prebuilds/linux-x64/copilot-launcher" && patchelf --set-interpreter "$L/ld-linux-x86-64.so.2" "$S/node_modules/@microsoft/copilot-sdk-linux-x64/prebuilds/linux-x64/copilot-launcher"
patchelf --set-rpath "$L" "$S/node_modules/@microsoft/copilot-sdk-linux-x64/prebuilds/linux-x64/copilot-runtime" && patchelf --set-interpreter "$L/ld-linux-x86-64.so.2" "$S/node_modules/@microsoft/copilot-sdk-linux-x64/prebuilds/linux-x64/copilot-runtime"
```