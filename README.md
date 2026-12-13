# profile · 3D 解释舞台

个人作品集站点，单文件离线 3D 能力网舞台（three.js 内联，无外部请求）。

- 线上地址：https://siyuanjun.github.io/profile/
- 发布方式：只有 `main` 一条分支，GitHub Pages 直接托管 `main` 根目录（`.nojekyll` 关闭 Jekyll），改完 `index.html` 推 `main` 即上线
- 视觉基调：深底 `#0A0E14`、青 `#00E5FF` 主色、品红 `#FF2D95` 辅助、琥珀 `#FFD166` 主线
- 形态：`network`（三轨能力网：Skill 工程 / Harness 编排 / 应用落地 → 工程化生产力）
- 行业方案：导航「方案」打开六类行业方案（金融监管 / 金融业务 / 知识管理 / 信创交付 / 法务 SaaS / 研发效能），数据在 `spec.json` 的 `solutions` 字段；支持 `#solutions` 深链直接展开

## 文件

| 文件 | 说明 |
| --- | --- |
| `index.html` | 交付物，也是 Pages 托管的入口页，断网双击可开 |
| `spec.json` | 全部内容与数据（节点、边、流程、技能、`form.rationale`） |
| `src/stage.html` | 运行时模板（DOM 层、样式、交互、渲染逻辑） |

## 改内容 / 重新构建

内容只改 `spec.json`；布局或交互改 `src/stage.html`。构建依赖 3d-stage-deck 技能底座：

```bash
DECK=<3d-stage-deck 技能底座路径>

# 1) 校验 spec（退出码必须为 0）
python3 "$DECK/scripts/spec_check.py" spec.json

# 2) 构建单文件
python3 "$DECK/scripts/build_stage.py" spec.json -o index.html --template src/stage.html
```

## 发布

只有一条 `main` 分支，Pages 源 = `main` 根目录，推上去就是线上：

```bash
git add -A && git commit -m "update: 内容调整" && git push origin main
```

不要新增 `gh-pages` 分支，也不要建 `dist/` 之类二级目录——入口必须是仓库根的 `index.html`。

## 数据口径

六个项目均标注「已实现」，每个都有本地仓库可证；六类行业方案只写项目名与功能方向，不写客户名，也不写表数、接口数、体量与效果数字；能力栈按五组分层（AI 工程 / 后端 / 数据与存储 / 前端 / 交付）列 32 项，不标等级、不写熟练度。
