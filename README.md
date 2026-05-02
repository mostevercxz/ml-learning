# ML Learning Notebooks

scikit-learn / XGBoost / LightGBM 学习笔记，自动构建为静态网站发布到 GitHub Pages。

## 在线浏览

每次 push 到 `main` 后，GitHub Actions 自动用 [Quarto](https://quarto.org) 构建站点并发布到 `gh-pages` 分支。Settings → Pages 配置为 `gh-pages` 分支即可。

## 本地预览

需要先安装 Quarto：

```bash
# Ubuntu / WSL
wget https://quarto.org/download/latest/quarto-linux-amd64.deb
sudo dpkg -i quarto-linux-amd64.deb
```

然后：

```bash
quarto preview        # 实时预览（默认 http://localhost:4444）
quarto render         # 构建到 _site/
```

构建只读取 notebook 已有的 cell 输出（`execute.enabled: false`），不会重跑代码，所以本地不需要装 sklearn / xgboost / lightgbm。

## 目录

- `sklearn-learning/` — scikit-learn 基础工具
- `xgboost-learning/` — XGBoost 集成原理与实战
- `lightgbm-learning/` — LightGBM 与对比实验
- `_quarto.yml` — Quarto 站点配置（导航、主题、渲染范围）
- `index.qmd` — 站点首页
