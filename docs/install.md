# Morphon Alpha 1 安装与首次启动

[English instructions](#install-morphon-alpha-1) · [界面走查](../demo/README.md) · [返回首页](../README.md)

这是 **0.1.0-alpha.1** 预览版。用下面的步骤可以在本机打开一个空工作区。调用模型需要你另行配置访问凭据。后续开发版的[试验记录](../demo/field-notes.md)不代表这个安装包的功能。

## 下载安装包

在一个新建的空目录里放入 [Alpha 1 发布页](https://github.com/NaiTangBaoBao/morphon/releases/tag/v0.1.0-alpha.1)上的 `SHA256SUMS` 和与你的电脑匹配的一个压缩包。在这个目录里打开终端。

| 系统 | 文件名 |
| --- | --- |
| macOS，Apple 芯片 | `morphon_0.1.0-alpha.1_darwin_arm64.tar.gz` |
| Linux，x86-64 | `morphon_0.1.0-alpha.1_linux_amd64.tar.gz` |

## 校验与解压

只运行对应系统的一组命令。第一条命令从清单中选出该平台的校验值。校验通过才会解压。检查输出中是否有 `OK` 和版本号 `0.1.0-alpha.1`。校验失败时请停止，重新下载同一版本的文件。

**macOS**

```sh
grep '  morphon_0\.1\.0-alpha\.1_darwin_arm64\.tar\.gz$' SHA256SUMS | shasum -a 256 -c - &&
  tar -xzf morphon_0.1.0-alpha.1_darwin_arm64.tar.gz &&
  ./morphon version
```

**Linux**

```sh
grep '  morphon_0\.1\.0-alpha\.1_linux_amd64\.tar\.gz$' SHA256SUMS | sha256sum -c - &&
  tar -xzf morphon_0.1.0-alpha.1_linux_amd64.tar.gz &&
  ./morphon version
```

## 打开工作区

1. 在刚才的终端启动后台服务，保持它运行。

   ```sh
   ./morphon daemon
   ```

2. 在**同一目录**打开第二个终端，启动本机界面。

   ```sh
   ./morphon gui --no-open
   ```

3. 用浏览器打开第二个终端打印的本机地址。首次启动时会看到「还没有会话」。如果提示「连不上 daemon」，先检查第一个终端里的服务是否还在运行，再确认两个终端的工作目录一致。
4. 结束预览时，先在第二个终端按 `Ctrl+C`，再在第一个终端按 `Ctrl+C`。关闭浏览器后，后台服务仍会运行。

![Linux 上首次打开的 Alpha 1 工作区，左侧有新建会话按钮，尚未选择会话](../assets/first-run.png)

## Install Morphon Alpha 1

You can open an empty workspace locally. Model calls require your own provider credentials. The [development trials](../demo/field-notes.md#english) cover later builds.

1. Download `SHA256SUMS` and one archive from [Alpha 1](https://github.com/NaiTangBaoBao/morphon/releases/tag/v0.1.0-alpha.1) into a new, empty directory. Choose `darwin_arm64` for Apple Silicon Macs or `linux_amd64` for x86-64 Linux.
2. Open a terminal in that directory. Run the [macOS or Linux commands above](#校验与解压) for your platform. They extract the archive only after the checksum passes. Look for `OK` and `0.1.0-alpha.1`. If verification fails, stop and download both files again.
3. Run `./morphon daemon` and leave it running. In a second terminal **in the same directory**, run `./morphon gui --no-open`. If the GUI cannot reach the daemon, check both the first terminal and the working directory.
4. Open the local address printed in the second terminal. The Chinese interface shows an empty session list on first launch, as pictured above. To stop the preview, press `Ctrl+C` in the GUI terminal, then in the daemon terminal. Closing the browser leaves the services running.
