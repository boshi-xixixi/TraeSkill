# 操作手册

AGENTS.md 只放红线，这里放完整命令。执行任何改动前先读 AGENTS.md 的硬性约定。

## 新增技能

```bash
mkdir -p .trae/Skills/15_New_Router
# 编写 SKILL.md 后建立链接
ln -sfn "$PWD/.trae/Skills/15_New_Router" ~/.trae-cn/skills/15_New_Router
```

新增后必须校验三件事：

1. `name` 是否与现有技能重复
2. 正文引用的绝对路径是否存在
3. 软链是否断

## 迁移已有技能进仓

中心目录里如果是真实目录而非软链，说明它还没纳入仓库：

```bash
cp -R ~/.trae-cn/skills/<name> .trae/Skills/<name>
# 确认 SKILL.md 存在后，删除原目录并改软链
rm -rf ~/.trae-cn/skills/<name>
ln -s "$PWD/.trae/Skills/<name>" ~/.trae-cn/skills/<name>
```

复制成功前不要删原目录。

## 新增第三方库

```bash
git clone --depth 1 https://github.com/<owner>/<repo> ~/Documents/SkillSources/<name>
git -C ~/Documents/SkillSources/<name> rev-parse HEAD
```

然后在 `sources.json` 追加条目，必填字段：

| 字段 | 含义 |
|---|---|
| `repo` | `owner/repo` |
| `ref` | 分支，通常 `main` |
| `commit` | 拉取时的完整 sha，用于复现 |
| `skill_root` | `SKILL.md` 所在相对路径 |
| `skill_count` | 技能数量 |
| `used_by` | 哪个本地技能引用它 |

不要把第三方目录复制进 `.trae/Skills`，也不要提交它们的文件。

## 同步

```bash
git add -A
git commit -m "feat: ..."
git push origin main
git push gitee main   # 首次需先 git remote add gitee <地址>
```

首次配置 Gitee：

```bash
git remote add gitee git@gitee.com:<用户名>/TraeSkill.git
git push gitee main
```

## 体检

```bash
# 断链
find -L ~/.trae-cn/skills -maxdepth 1 -type l ! -exec test -e {} \; -print

# 重名
python3 - <<'PY'
import os, re, collections
base = os.path.expanduser('~/.trae-cn/skills')
names = collections.defaultdict(list)
for d in os.listdir(base):
    p = os.path.join(base, d, 'SKILL.md')
    if not os.path.exists(p): continue
    m = re.search(r'^name:\s*(.+)$', open(p, encoding='utf-8', errors='ignore').read(1500), re.M)
    if m: names[m.group(1).strip()].append(d)
for k, v in names.items():
    if len(v) > 1: print(k, v)
PY
```

## 新设备恢复

```bash
git clone git@gitee.com:<用户名>/TraeSkill.git ~/Documents/TraeSkill
cd ~/Documents/TraeSkill
# 1. 按 sources.json 拉第三方（目前手动，bootstrap.sh 待补）
# 2. 建立各 Agent 软链
ln -sfn "$PWD/.trae/Skills"/* ~/.trae-cn/skills/ 2>/dev/null
```

注意：`~/.agents/skills` 不要改成软链，它与中心目录会形成循环。
