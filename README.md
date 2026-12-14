# ICU 临床工具箱 (ICU Hub)

重症医学常用网页工具聚合入口，已部署至 Cloudflare Pages：https://icu-hub.pages.dev/

## 内置工具
- **ICU 抗生素**：https://icu-abx-pwa.pages.dev/
- **儿科抗生素**：https://peds-abx-pwa.pages.dev/
- **ICU-CRRT**：https://crrt-pwa.pages.dev/
- **ICU 床旁超声**：https://icu-ccus-pocket.pages.dev/
- **血气分析助手**：https://abg-analyzer-pwa.pages.dev/
- **ICU 危重症规范**：https://icu-protocols-pwa.pages.dev/
- **胸部CT与气管镜图谱**：https://chest-ct-atlas-pwa.pages.dev/

## 如何新增工具
编辑 `apps.json`，按如下格式追加一条记录即可：

```json
{
  "id": "tool-id",
  "name": "工具名称",
  "subtitle": "一句话简介",
  "url": "https://example.pages.dev/",
  "category": "分类",
  "accent": "#0ea5e9",
  "badge": "TAG"
}
```
