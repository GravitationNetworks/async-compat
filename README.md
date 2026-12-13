# async-compat 补丁归档

上游为 [smol-rs/async-compat](https://github.com/smol-rs/async-compat)。`BASE` 指向上游 0.2.5 发布后的分叉点，`series` 按顺序列出生成 Core 锁定的 0.2.5 集成提交所需的补丁。保留上游 [Apache-2.0](LICENSE-APACHE) 与 [MIT](LICENSE-MIT) 双许可证。

| 补丁 | 用途 | 来源提交 |
| --- | --- | --- |
| 001 | 允许应用注入已构建的 Tokio 运行时，供当前线程没有 Tokio 上下文时使用 | `4179c2d9f4e84969bed8ee0f592fe8be04bbd397` |
| 002 | 通过 `Result` 报告重复设置，并返回未被接管的运行时 | `bbec868ce06cfb8b7e75b61fd72236c426db32a1` |
| 003 | 公开 `get_runtime_handle()` | 见下方集成提交 |

Core 的 `apps/ring-client/src/app/setup.rs` 注入多线程运行时，并在同步构造函数中获取句柄、调用 `block_on`。 `apps/ring-service/src/lib.rs` 注入配置了线程栈大小的运行时，并通过返回值报告重复初始化。

## 回放验证

从归档分支根目录执行以下命令。仓库须已取得基线和 Core 的 `Cargo.toml` 与 `Cargo.lock` 共同锁定的集成提交。验证使用独立的临时索引，回放后比较完整 Git 树。

```sh
(
  set -eu
  integration=b548dd625cbe78d4b6d2eef054cd04450ed5c888
  base=$(cat BASE)
  scratch=$(mktemp -d /tmp/fork-patch-replay.XXXXXXXX)
  export GIT_INDEX_FILE="$scratch/index"
  trap 'rm -f "$GIT_INDEX_FILE"; rmdir "$scratch"' EXIT
  git read-tree "$base"
  while IFS= read -r patch; do
    git apply --cached --whitespace=error "$patch"
  done < series
  test "$(git write-tree)" = "$(git rev-parse "$integration^{tree}")"
)
```

## 升级

上游 [0.2.7](https://github.com/smol-rs/async-compat/releases/tag/v0.2.7) 包含 [`fe25781`](https://github.com/smol-rs/async-compat/commit/fe2578186cc86a7d376dfe888da9cc044c56f28a) 提供的 `set_fallback_runtime()`。该 API 配置建造器并报告重复初始化，启用 `multi-thread` 后可保留多线程调度、线程名和栈大小。它接管运行时的构建，且句柄获取函数仍为私有。迁移 Core 的两处初始化并验证启动语义后可移除 001 和 002。同步构造器仍需公开的句柄时，迁移 003 到新基线。更新 `BASE`、`series` 和集成提交后，重新验证完整 Git 树。
