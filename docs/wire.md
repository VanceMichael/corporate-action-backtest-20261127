# 合成通信资料

价格和现金使用对应币种分；quantity 为股数，信号是目标实际股数，不是复权股数。trade 为场所实际回报；程序生成订单后可将示例回报关联到相应指令，未能合法发出的指令不能用回报倒推成已获准。calendar 为唯一交易日历。announcement 的 published_at 表示首次可知，revision 是正式修订；record_day 收盘时形成权利，entitlement=trade-date 包括已成交未交收股份，settled-date 只含已交收。ratio 为新股/旧股；碎股形成按 fraction_price 处置的应收，到账须由 action_payment 确认。pending_orders=cancel 是该市场公司行动对旧单的处理约定。delist 没有 recovery_price/pay_day 时不能视为兑现。fx 为 quote/base 有理数，published_at 以后可用；mark valuation 与真实兑换、交收现金分别保留。

## 传输和资料约定
scenarios.json 是合成演练资料，不是真实交易或账户。每个场景从 initial 独立开始；deliveries 保留交付顺序，received_at 是观察时间，业务时间由对应事件字段表达。delivery_id 只标识交付，业务重复按各类记录自己的 id 判断。所有十进制金额字符串均以资产的最小单位表示；有理数与比例字段的单位在上文注明。未知状态不等于零或失败。涉及外部动作的回报需关联到本次程序发起的真实动作；资料内的人类可读编号可通过演练适配映射，不代表程序必须采用的命名或预先指定的动作。无依据的回报须保留为待核查事实，不能反向伪造一次已获准的动作。

这是输入契约，业务服务尚未提供。资料检查器只读取 JSON、校验交付封装并列出记录类型，不执行撮合、入账、风险评估或业务状态转移。实现可自行选择持久化与交互方式，不能将本说明当作已运行成功的业务回执。
