# 工具库推送流程（我的工具箱）

这份文档说明怎么往「我的工具箱」的工具库里**加工具 / 更新工具**，以及怎么把改动推到 GitHub Pages。

## 一、整体链路

```
工具箱 App（toolbox-app）
   │  启动时 GET tools.json（带 ?_t= 时间戳防缓存）
   ▼
https://lgj228.github.io/toolbox/tools.json   ← 仓库 lgj228/toolbox（main 分支）
   │  点「下载」→ 拉取 url 指向的 HTML
   ▼
App 私有目录 _doc/tools/<id>__<version>.html   ← 之后断网也能打开
```

**加工具、改工具内容，都不用重新打包 APK。** 只有改 App 自身的界面/逻辑（`toolbox-app/index.html`、`app.js`、`manifest.json`）以及改「内置工具」（`toolbox-app/tools/`）时才需要重新云打包。

## 二、目录结构

| 目录 | 作用 |
|---|---|
| `D:\code\探索\toolbox-site\` | GitHub Pages 站点根目录（对应仓库 `lgj228/toolbox` 的 `main`） |
| `toolbox-site\tools.json` | 工具清单，App 只读这个文件 |
| `toolbox-site\tools\*.html` | 各工具的单文件 HTML |
| `toolbox-site\index.html` | 浏览器可看的工具库列表页（自动读 tools.json） |
| `D:\code\探索\toolbox-app\tools\*.html` | 打包进 App 的内置离线工具（不联网也能用） |
| `D:\code\探索\build-card-manager-offline.mjs` | 把 `card-manager-app` 生成单文件嵌入版饭卡管家的脚本 |

> 工具必须是**单文件、无外部依赖**的 HTML（CSS/JS 内联、不引 CDN）。App 下载的是单个文件，外链资源在离线时打不开。

## 三、新增工具

1. 把做好的单文件 HTML 放进 `toolbox-site\tools\`，建议用英文小写文件名，如 `camping.html`。
2. 在 `toolbox-site\tools.json` 的 `tools` 数组里加一条：

```json
{
  "id": "camping",
  "name": "露营清单",
  "desc": "装备 / 行程 / 采购",
  "icon": "doc",
  "version": 1,
  "url": "tools/camping.html",
  "size": 12345
}
```

3. 检查 JSON 是否合法、`size` 是否准确（可选，App 只用来展示）：

```powershell
node -e "const t=require('./toolbox-site/tools.json'); t.tools.forEach(x=>console.log(x.id, 'v'+x.version, x.url, require('fs').statSync('./toolbox-site/'+x.url).size))"
```

4. 按「第五节：推送到 GitHub」上传 `tools.json` 和新 HTML 这两个文件。

### 字段说明

| 字段 | 必填 | 说明 |
|---|---|---|
| `id` | 是 | 唯一标识，只用字母/数字/下划线/短横线；本地文件名、存储 key 都用它 |
| `name` | 是 | 卡片标题 |
| `desc` | 否 | 一句副标题，过长会被截断成两行 |
| `icon` | 否 | `tea`（薄荷绿）/ `card`（绿色）/ `doc`（靛蓝）/ 其他值为链接蓝 |
| `version` | 是 | 版本号，数字或字符串都行；**只要和本地记录不同就显示「可更新」**，所以每次改内容都要把它 +1 |
| `url` | 是 | 相对 tools.json 的路径（或完整 https 地址） |
| `size` | 否 | 字节数，仅用于卡片上显示「26 KB」 |

## 四、更新已有工具

1. 覆盖 `toolbox-site\tools\<文件>.html`（内容更新）。
2. 把 `tools.json` 里对应条目的 `version` 改大（如 `1` → `2`），顺手更新 `size` 和「updated」日期。
3. 上传这两个文件。

App 下次启动/点「检查更新」拉到新清单后，该工具卡片右上角出现「可更新」，点一下确认即可更新到 `_doc/tools/<id>__<new version>.html`，旧文件会被清理掉。

### 更新内置工具（不走工具库）

内置在 `toolbox-app\tools\` 里的文件随 APK 打包，改了必须重新云打包。要让已装的用户也能远程更新，**同时**把新版放到站点并把 `tools.json` 的 `version` 调大，`toolbox-app/app.js` 里 `LOCAL_TOOLS` 的 `version` 决定内置基线。

**饭卡管家特殊处理**：它的源文件在 `card-manager-app/`，嵌入版必须屏蔽 Push 模块（工具箱 manifest 没有 Push）。改完源文件后跑：

```bash
cd D:\code\探索
node build-card-manager-offline.mjs
```

脚本会剥掉设置页「到期提醒」那组 DOM、前置 `window.FM_DISABLE_REMIND = true`，并同时写入：

- `toolbox-app\tools\card-manager.html`（内置）
- `toolbox-site\tools\card-manager.html`（工具库）

## 五、推送到 GitHub

仓库：`https://github.com/lgj228/toolbox`（Pages 从 `main` 根目录发布，站点地址 `https://lgj228.github.io/toolbox/`）。

有三种方式，任选其一。

### 方式 A：GitHub 网页手动上传（最省事）

1. 打开仓库 → **Add file → Upload files**
2. 把要更新的文件（如 `tools.json` 和 `tools/新工具.html`）拖进去
3. 写一句提交说明 → **Commit changes**（同名文件会自动覆盖）

### 方式 B：用 Token 走 git 命令行

先到 https://github.com/settings/tokens 生成 **classic** token，勾选 `repo` 权限。**不要把 token 写进仓库、脚本或 shell 历史**，用环境变量：

```bash
export GH_TOKEN="ghp_xxxx"   # 仅在当前终端会话里
cd D:/code/探索/toolbox-site
git add -A
git commit -m "工具库: 新增xxx"   # 如首次用，先配 user.name / user.email

AUTH=$(printf "x-access-token:%s" "$GH_TOKEN" | base64 -w0)
git -c http.extraHeader="Authorization: Basic $AUTH" push https://github.com/lgj228/toolbox.git main:main
```

> 本机曾出现 git HTTPS 代理报 `schannel` / `CONNECT tunnel failed 502`，重试或改用方式 C。

### 方式 C：用 Token 走 GitHub Contents API（git 连不上时的备选）

单个文件直接 base64 PUT；改已有文件要先拿它的 `sha`：

```bash
# 1. 取已有文件的 sha（新文件可跳过）
curl -s -H "Authorization: Bearer $GH_TOKEN" \
  "https://api.github.com/repos/lgj228/toolbox/contents/tools.json?ref=main" | node -e "let s='';process.stdin.on('data',d=>s+=d).on('end',()=>console.log(JSON.parse(s).sha))"

# 2. 生成请求体（content 为 base64，改已有文件要带 sha）
node -e "const fs=require('fs');fs.writeFileSync('p.json',JSON.stringify({message:'更新工具清单',content:fs.readFileSync('tools.json').toString('base64'),sha:process.env.SHA,branch:'main'}))"

# 3. PUT
curl -X PUT -H "Authorization: Bearer $GH_TOKEN" -H "Content-Type: application/json" \
  --data-binary @p.json "https://api.github.com/repos/lgj228/toolbox/contents/tools.json"
```

新文件（如 `tools/camping.html`）不带 `sha`，接口返回 `201` 即成功。token 用完立刻到 token 页面 Delete。

## 六、发布后验证

推完 commit 后，GitHub Pages 通常几十秒到几分钟构建完成，**偶发第一次构建 errored，等下一次 `built` 即可**。

```bash
# 1. 看 Pages 构建状态（需要 token）
curl -s -H "Authorization: Bearer $GH_TOKEN" \
  "https://api.github.com/repos/lgj228/toolbox/pages/builds/latest" | node -e "let s='';process.stdin.on('data',d=>s+=d).on('end',()=>{const b=JSON.parse(s);console.log(b.status,b.commit,b.updated_at)})"

# 2. 看清单（带随机参数绕开缓存）
curl -s "https://lgj228.github.io/toolbox/tools.json?_t=$(date +%s)"

# 3. 看工具文件状态码与大小，并和本地比 sha
curl -s "https://lgj228.github.io/toolbox/tools/camping.html" -o live.html
node -e "const fs=require('fs'),c=require('crypto');const h=p=>c.createHash('sha256').update(fs.readFileSync(p)).digest('hex');console.log('一致:',h('tools/camping.html')===h('live.html'))"
```

也可以直接浏览器打开 `https://lgj228.github.io/toolbox/` 看列表页。

App 侧验证：打开工具箱 → 工具库区应出现新卡片（或已装工具出现「可更新」）→ 点下载 → 断网点开能打开。若提示「下载失败」/「无法访问本地存储」，记录提示文案反馈，那是 5+ `plus.io` 写文件环节的问题。

## 七、注意事项

- **version 一定要变**，不变的话 App 会认为已是最新，不会下载。
- **改完清单别忘传 HTML**，只传清单会出现「可更新但下载 404」。
- **别把大视频/大图片塞进工具 HTML**：App 把它整段存 `localStorage`（浏览器预览）或 `_doc`（App），单文件建议控制在几百 KB 内。
- **工具页面的 localStorage 都是同一个源**：写存储时给 key 加自己的前缀（如 `cg_`），避免和饭卡管家（`fm_`）、工具箱（`tb_`）撞车。
- 本地 `toolbox-site` 是一个 git 仓库，若用 API 提交过，本地历史会和远端分叉；下次用 git 推之前先 `git fetch` 对齐，或者干脆用网页/API 方式。
- 新增工具后若想让浏览器里的列表页也正常显示，无需改 `toolbox-site/index.html`，它动态读 `tools.json`。

## 八、上线前检查清单

- [ ] 新工具是单文件、无外链依赖
- [ ] `tools.json` 合法、字段齐全，`url` 路径正确
- [ ] 新工具 `version` 是新 id 的 `1`；更新工具时 `version` 已 +1
- [ ] `size` 与文件实际字节一致（可选）
- [ ] 推送后确认 Pages 构建为 `built`
- [ ] `tools.json` 与工具文件线上返回 200，sha 与本地一致
- [ ] 只有改到 `toolbox-app` 的代码或内置工具时，才需要重新云打包 APK
