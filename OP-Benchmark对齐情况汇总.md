| API | 是否对齐 | 是否更新到json配置 | 说明 |
|---|---|---|---|
| abs | 是 | 是 | 
| assign | 是 |
| batch_norm | 是 | 是 | 部分对齐 |
| cast | 是 |
| concat | 是 | 是 |
| conv2d | 是 | 是 | 部分参数对齐 |
| conv2d_transpose | 
| cumsum | 是 | 是 | 调整了atol
| dropout | 否 | 是 | API本身具有随机性 |
| elementwise_xxx | 是 | 是
| embedding | 是 |
| exp | 是 | 是
| expand | 是 | 是 
| fc | 是 | 是 
| fill_constant | 是 | 是
| gather | 是 |
| matmul | 是 |
| one_hot | 是 |
| pool2d | 否 |
| reduce_mean | 是 | 是
| reduce_sum | 是 |
| reshape | 是 |
| scale | 是 | 是
| sigmoid | 是 | 是
| slice | 是 |
| softmax | 是 |
| softmax_with_cross_entropy | 否 | | TF的label参数是一个one-hot向量 |
| split | 是 |
| square | 是 | 是
| squeeze | 是 |
| stack | 是 |
| topk | 是 |
| transpose | 是 |
| unsqueeze | 是 | 是