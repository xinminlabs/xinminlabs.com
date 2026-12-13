# xinminlabs.com

## Develop

```
bundle exec middleman server
```

## Deploy

站点托管在 **Cloudflare Pages** 上，手动上传部署（无 CI）。

首次使用先登录一次，二选一：

```
npx wrangler login
```

或直接用 API Token（适合非交互环境）：

```
export CLOUDFLARE_API_TOKEN=...
export CLOUDFLARE_ACCOUNT_ID=...   # 账号下有多个 Cloudflare account 时才需要
```

然后每次部署：

```
bin/deploy
```

这条命令等价于：

```
bundle exec middleman build
npx wrangler pages deploy --branch=main --commit-dirty=true
```

预览环境（不影响生产域名）：

```
CF_PAGES_BRANCH=preview bin/deploy
```

### 配置说明

- `wrangler.jsonc` 里的 `name` 是 Pages 项目名（`xinminlabs`），`pages_build_output_dir` 指向 `build/`。
- 项目已存在，生产分支是 `main`。注意本仓库主分支叫 `master`，两者不同名，
  所以 `bin/deploy` 里写死了 `--branch=main`，不能用当前 git 分支，否则会部署成预览环境。
- 自定义域名 `xinminlabs.com` 和 `www.xinminlabs.com` 已经挂在这个 Pages 项目上。
