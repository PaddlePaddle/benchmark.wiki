| 编号 | API | 是否对齐 | 是否更新到json配置 | 说明 |
|---|---|---|---|---|
| 1 | abs | 是 | 是 | 
| 2 | assign | 是 |
| 3 | batch_norm | 是 | | 部分对齐 |
| 4 | cast | 是 |
| 5 | concat | 是 | 是 |
| 6 | conv2d | 是 | 是 | 部分参数对齐 |
| 7 | conv2d_transpose | 
| | cumsum | 是 | 是 | 调整了atol
| 8 | dropout | 否 | | API本身具有随机性 |
| 9 | elementwise_add | 是 |
| 10 | elementwise_mul | 是 |
| 11 | embedding | 是 |
| | exp | 是 | 是
| 12 | expand | 是 | 是 
| 13 | fc | 是 | 是 
| 14 | fill_constant | 是 | 是
| 15 | gather | 是 |
| 16 | matmul | 是 |
| 17 | one_hot | 是 |
| 18 | pool2d | 否 |
| 19 | reduce_mean | 是 | 是
| 20 | reduce_sum | 是 |
| 21 | reshape | 是 |
| 22 | scale | 是 | 是
| 23 | sigmoid | 是 | 是
| 24 | slice | 是 |
| 25 | softmax | 是 |
| 26 | softmax_with_cross_entropy | 否 | | TF的label参数是一个one-hot向量 |
| 27 | split | 是 |
| 28 | square | 是 | 是
| 29 | squeeze | 是 |
| 30 | stack | 是 |
| 31 | topk | 是 |
| 32 | transpose | 是 |
| 33 | unsqueeze | 是 | 是