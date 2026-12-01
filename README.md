# pairwise-clipboard-history-panel

## 领域

应用开发

## 主题

剪贴板历史面板抓取与去重

## 说明

抓取按变更完成、去重按来源加内容、焦点按不夺取策略。

## 目录

- `desktop/__init__.py`
- `desktop/clippanel.py`：15 个待实现函数，当前全部抛出 `NotImplementedError`
- `tests/test_clippanel.py`：15 个参数化用例
- `conftest.py`：把仓库根目录加入 `sys.path`

## 运行

```bash
python -m pytest -q
```

初始状态：15 个用例全部失败。
