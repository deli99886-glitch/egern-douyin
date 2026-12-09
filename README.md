# egern-douyin

抖音直连规则集，用于 Egern / Surge。

## 规则集地址

```
https://cdn.jsdelivr.net/gh/deli99886-glitch/egern-douyin@main/douyin-cn-direct.list
```

备用：

```
https://raw.githubusercontent.com/deli99886-glitch/egern-douyin/main/douyin-cn-direct.list
```

## 用法（Egern）

```yaml
rule_set:
  - name: douyin_direct
    url: https://cdn.jsdelivr.net/gh/deli99886-glitch/egern-douyin@main/douyin-cn-direct.list
    policy: DIRECT
```

条目不含策略列，策略在引用处指定。

## 覆盖范围

抖音 App 本体 + 字节系共享 CDN/GSLB/TOS/电商/图片/视频分发基础设施；已排除头条/飞书/番茄/穿山甲等其它字节产品。

来源：blackmatrix7/ios_rule_script ByteDance 表按关键词过滤 + DouYin 子表 + 上游多表并集，共 84 条有效域名。
