# awe0io/webmail（Bulwark 中文版）

Fork 自 [bulwarkmail/webmail](https://github.com/bulwarkmail/webmail)，给 mail.fly.ngo 这台服务器上的网页邮箱（webmail.fly.ngo）用。Claude Code、Codex、Antigravity 都读这份。

## 改了什么

- `zh` 分支从上游的发布 tag 拉出来（现在是 `1.22.2`），只多三样：
  - `locales/zh/common.json` 补上了上游中文包里还是英文的一百多条（账户列表备份、推送、日期格式、联系人详情等）。上游用「账户」「您」，补的时候跟着用。
  - `i18n/routing.ts`：设了默认语言就不按浏览器语言切换（见下）。
  - 这份 `AGENTS.md`。
- 镜像构建时加 `--build-arg NEXT_PUBLIC_DEFAULT_LOCALE=zh`。上游只在浏览器语言不受支持时才用这个默认值，英文浏览器照样是英文；`i18n/routing.ts` 里加了 `localeDetection: !envDefaultLocale`，设了默认语言，服务器端就不看浏览器的 Accept-Language 和 `NEXT_LOCALE` cookie，一律先出中文，英文浏览器也是。用户在设置里自己选过语言的，选择存在浏览器里，页面加载后照样切过去。

## 构建和部署

在服务器上（aarch64，4 核）：

```sh
cd ~/github.com/awe0io/webmail && git switch zh
sudo docker build --build-arg NEXT_PUBLIC_DEFAULT_LOCALE=zh --build-arg GIT_COMMIT=$(git rev-parse --short HEAD) -t awe0io/bulwark-zh:1.22.2 .
```

`/opt/mail/docker-compose.yml` 里 `bulwark` 服务的 `image` 指向 `awe0io/bulwark-zh:<版本>`（镜像只在这台服务器本地，没推到镜像仓库），然后 `cd /opt/mail && sudo docker compose up -d bulwark`。改回官方版就把 image 换回 `ghcr.io/bulwarkmail/webmail:<版本>`。

## 升级上游

1. `git fetch upstream --tags`，`git rebase --onto <新 tag> <旧 tag> zh`；`common.json` 冲突时两边都留，上游新加的 key 以上游为准。
2. 找还是英文的条目：`locales/en/common.json` 和 `locales/zh/common.json` 按 key 对比，值相同、又不是品牌名、协议名或示例地址的，补上中文。文件是 CRLF 换行，别整个重新格式化。
3. 重新构建、部署，推到 `origin zh`。

能回馈上游的翻译，先问用户再给 bulwarkmail/webmail 提 PR。

这一百多条已经提交上游：bulwarkmail/webmail#2088（分支 `i18n/zh-fill-missing`，基于上游 main；“Spam Siege”是游戏名，上游 PR 里按其他语言保留英文）。合并后，下次 rebase 到新 tag 时 `common.json` 里这些行会和上游一致，冲突取上游即可。
