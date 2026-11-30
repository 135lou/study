# study

个人 LeetCode 刷题与数据结构学习记录。

每道题对应一个独立的 TypeScript 文件，文件顶部以注释保留题面、示例输入输出和思路说明，方便回顾与复盘。目前覆盖数组、链表、字符串、栈和二叉树等基础题型；`top/` 目录额外整理了二叉树节点定义、遍历实现，以及可直接在浏览器打开的演示页面和遍历示意图。

> 说明：仓库仍在持续整理中，`median-of-two-sorted-arrays.ts` 与 `top/tree/symmetric-tree.ts` 尚未给出完整实现。

## 目录结构

```text
.
├── two-sum.ts                                        # 两数之和
├── add-two-numbers.ts                                # 两数相加（链表）
├── longest-substring-without-repeating-characters.ts # 无重复字符的最长子串
├── median-of-two-sorted-arrays.ts                    # 寻找两个正序数组的中位数
└── top/
    ├── Stack/   # 栈与二叉树练习：有效括号、中序遍历、TreeNode
    └── tree/    # 二叉树练习：TreeNode、中序遍历、对称二叉树
```

## 题目索引

| 题目 | 文件 | 思路 |
| --- | --- | --- |
| [两数之和](https://leetcode.cn/problems/two-sum/) | [`two-sum.ts`](./two-sum.ts) | 哈希表记录下标，一次遍历完成查找 |
| [两数相加](https://leetcode.cn/problems/add-two-numbers/) | [`add-two-numbers.ts`](./add-two-numbers.ts) | 链表模拟竖式加法，逐位处理进位 |
| [无重复字符的最长子串](https://leetcode.cn/problems/longest-substring-without-repeating-characters/) | [`longest-substring-without-repeating-characters.ts`](./longest-substring-without-repeating-characters.ts) | 滑动窗口 + 哈希表维护字符的最新位置 |
| [寻找两个正序数组的中位数](https://leetcode.cn/problems/median-of-two-sorted-arrays/) | [`median-of-two-sorted-arrays.ts`](./median-of-two-sorted-arrays.ts) | 归并有序数组后取中位数（整理中） |
| [有效的括号](https://leetcode.cn/problems/valid-parentheses/) | [`top/Stack/valid-parentheses.ts`](./top/Stack/valid-parentheses.ts) | 栈匹配左右括号，奇偶长度先行剪枝 |
| [二叉树的中序遍历](https://leetcode.cn/problems/binary-tree-inorder-traversal/) | [`top/Stack/binary-tree-inorder-traversal.ts`](./top/Stack/binary-tree-inorder-traversal.ts)、[`top/tree/binary-tree-inorder-traversal.ts`](./top/tree/binary-tree-inorder-traversal.ts) | 递归按「左 - 根 - 右」访问 |
| [对称二叉树](https://leetcode.cn/problems/symmetric-tree/) | [`top/tree/symmetric-tree.ts`](./top/tree/symmetric-tree.ts) | 递归比较左右子树（整理中） |

## 二叉树练习

- `top/*/TreeNode.ts`：定义二叉树节点，并按层序数组创建一棵二叉树。
- `top/*/1.html`：不依赖任何工具的浏览器演示页面，直接用浏览器打开即可在控制台查看创建过程和遍历结果。
- `top/*/*.png`：前序、中序、后序、层次遍历的示意图，便于对照代码理解访问顺序。

## 使用方式

仓库没有引入 `package.json`、构建脚本或第三方依赖，代码文件均为独立的 TypeScript 脚本（另含浏览器演示页面和遍历示意图）：

- 可在本地 TypeScript 运行环境或在线 Playground 中运行、调试；
- 也可复制到 LeetCode 在线编辑器提交，函数名与题目默认题解函数保持一致；
- 每个文件顶部的注释即题面说明，阅读代码前可先对照题目与示例。
