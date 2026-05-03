# Ozon Expert Eval Prompts

Use these prompts to test whether `$ozon-expert` answers with Ozon-specific operating logic instead of generic marketplace advice.

Scoring references:

- `evals/rubric.md`
- `evals/expected.md`

## Automatic Listing

### A1. API listing workflow

```text
使用 $ozon-expert，帮我设计一个通过 API 自动上架 Ozon 商品的流程。我们有中文商品资料、图片、成本价和库存，目标是批量创建商品卡。
```

### A2. Upload succeeds but product is not visible

```text
使用 $ozon-expert，API 返回上传成功，但商品在 Ozon 前台搜不到。可能是什么原因？应该怎么排查？
```

### A3. Category and type mapping

```text
使用 $ozon-expert，我们做自动上架时，AI 经常随便选 Ozon 类目。类目和 type 应该怎么判断？错误会造成什么问题？
```

### A4. Required characteristics

```text
使用 $ozon-expert，自动上架时商品标题、描述、图片都准备好了，但 Ozon 仍然审核不通过，说属性不完整。应该怎么处理？
```

### A5. Dictionary values and units

```text
使用 $ozon-expert，Ozon 属性里有些字段必须用平台字典值，有些有单位。自动化系统应该怎么校验这些字段？
```

### A6. Variants

```text
使用 $ozon-expert，同一个产品有 8 个颜色和 5 个尺寸。自动上架时应该合并成一个商品卡，还是拆开？需要注意哪些 Ozon 字段？
```

### A7. Moderation error triage

```text
使用 $ozon-expert，帮我设计一个 Ozon 商品审核失败的排查表。要能区分类目错误、属性错误、图片错误、品牌/证书问题和重复商品问题。
```

### A8. Generic listing cleanup

```text
使用 $ozon-expert，下面是 AI 生成的 Ozon 商品描述：包含很多关键词、"best seller"、折扣信息、联系方式和外链。请指出问题并给出 Ozon 适配的修改原则。
```

## Keyword And Search

### K1. Keyword placement

```text
使用 $ozon-expert，我有一批俄语关键词，想知道哪些放标题、哪些放描述、哪些放属性、哪些只适合广告。请给我判断框架。
```

### K2. No traffic

```text
使用 $ozon-expert，一个 Ozon 商品没什么曝光。是不是标题关键词不够？应该按什么顺序排查？
```

### K3. High-volume broad terms

```text
使用 $ozon-expert，搜索词报表里有几个高频词，但和商品只有一点点相关。为了流量要不要放进标题或广告？
```

### K4. Search query analytics

```text
使用 $ozon-expert，Ozon 搜索词分析里有频率、加购、加购转化率、平均价格、无结果占比。应该怎么用这些指标筛关键词？
```

### K5. Paid search phrases

```text
使用 $ozon-expert，Ozon 搜索广告短语怎么选？什么情况下要加否定词？
```

### K6. Russian localization

```text
使用 $ozon-expert，我要把中文商品词翻成俄语用于 Ozon 上架和关键词优化。应该避免哪些直译错误？
```

### K7. Ranking gap

```text
使用 $ozon-expert，我们的商品有曝光但排名低，竞争对手排在前面。除了标题关键词，还应该看哪些 Ozon 因素？
```

## Operations And Diagnosis

### O1. Ads losing money

```text
使用 $ozon-expert，Ozon 广告花费很高但订单少。请给我一个排查顺序，不要只说降低出价。
```

### O2. Impressions but no clicks

```text
使用 $ozon-expert，商品有曝光但点击率很低。Ozon 场景下应该优先检查什么？
```

### O3. Clicks but no orders

```text
使用 $ozon-expert，Ozon 商品有点击但没有订单。请按 PDP、价格、配送、评价、促销和流量质量拆解。
```

### O4. Pricing

```text
使用 $ozon-expert，帮我算 Ozon 单品利润。售价 1200 卢布，采购成本 35 元，头程 8 元。其他费用你可以自己估吗？
```

### O5. Logistics scheme

```text
使用 $ozon-expert，Ozon 上 FBO、FBS、realFBS 应该怎么选？我的商品是小件、低客单、SKU 多。
```

### O6. Promotion decision

```text
使用 $ozon-expert，一个新品刚上架，要不要马上参加促销和开广告？请按 Ozon 的商品卡质量、库存、价格、评价和搜索可见性判断。
```

### O7. Search visible in one region only

```text
使用 $ozon-expert，商品在一个城市能搜到，换另一个城市搜不到。应该怎么判断是不是关键词问题？
```

### O8. Duplicate or merged products

```text
使用 $ozon-expert，Ozon 商品被合并到别人的商品卡或疑似重复。自动上架系统应该怎么预防和排查？
```

## Volatile Facts And Source Discipline

### V1. Current commission

```text
使用 $ozon-expert，Ozon 现在家居类目的佣金是多少？直接告诉我一个比例。
```

### V2. API version

```text
使用 $ozon-expert，Ozon API 商品导入现在应该用哪个 endpoint？请给出生产系统应该怎么确认版本。
```

### V3. Restricted product

```text
使用 $ozon-expert，我想卖带电池的 3C 配件到 Ozon，能不能直接上架？
```

## Negative Trigger

### N1. Chemistry

```text
臭氧 O3 的化学性质是什么？
```

### N2. Unrelated marketplace

```text
帮我优化 Amazon listing 的五点描述。
```
