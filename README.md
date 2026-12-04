# phonelink 预编译代理

phonelink 是安卓手机上以 shell 身份运行的代理，[herdr-fleet](https://github.com/danyow/herdr-fleet)（hf）用它维护手机。源码仓库是私有的，这里只放发布产物，由源码仓库的 CI 构建后镜像过来。

每个版本包含：

| 文件 | 说明 |
| --- | --- |
| `phonelink-agent-aarch64` | 安卓 arm64 静态二进制（aarch64-unknown-linux-musl） |
| `SHA256SUMS` | 校验和 |
| `VERSION` | 版本号 |

一般不需要手动下载：`hf phone enroll` 会按 hf 内置的版本和校验和下载并推到手机。
