# tavo-themes

Tavo 聊天主題用的素材圖床。這裡的圖由主題的 CSS 直接讀取，透過 jsDelivr 提供：

```
https://cdn.jsdelivr.net/gh/algae1217aglae-ui/tavo-themes@main/assets/<檔名>
```

## 收錄的主題

| 主題 | 素材前綴 |
|---|---|
| 蝶 · 晝／夜 | `butterfly-*`、`floral-*`、`divider-*`、`send-butterfly` |
| 蝶・手帳 晝／夜 | `sp-*`（`-d` 晝、`-n` 夜） |
| 水墨 · 此間 | `ink-*` |
| 宮廷 · 晝／夜 | `ct-*` |
| 紅心皇后 | `qn-*` |
| 兔兔咖啡 | `cf-*` |
| 賽博實況 | `cy-*` |
| 偵探卷宗 | `dt-*` |
| 月光酒館 | `dc-*` |

## 怎麼用

在 Tavo 匯入主題檔（`.thm`）就好，主題會自己從這裡讀圖。
場景卡是另外一個插件（`蝶 · 場景卡`），檔案在 `plugin/`，要一起裝，主題才會出現場景卡。

## 字型

`fonts/` 裡的字型都是 SIL Open Font License 1.1：

- `naikai.woff2`：內海字體 NaikaiFont（[max32002/naikaifont](https://github.com/max32002/naikaifont)）
- `fraunces-*.woff2`：Fraunces（[undercasetype/Fraunces](https://github.com/undercasetype/Fraunces)）
