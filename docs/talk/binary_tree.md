---
title: 二叉树三种遍历
createTime: 2026/11/24 11:03:27
permalink: /article/p2macbyb/
---
# 二叉树三种遍历

很基础的内容，还是简要说明吧。递归写法就不说了，早教。

```c++
struct TreeNode {
    int val;
    TreeNode *left;
    TreeNode *right;
};
```

```c++
vector<int> preorderTraversal(TreeNode* root) {
    stack<TreeNode*> stk;
    vector<int> ans;

    while (root || !stk.empty()) {
        while (root) {
            stk.push(root);
            ans.push_back(root->val);
            root = root->left;
        }
        root = stk.top();
        stk.pop();
        root = root->right;
    }

    return ans;
}
```

```c++
vector<int> inorderTraversal(TreeNode* root) {
    stack<TreeNode*> stk;
    vector<int> ans;

    while (root || !stk.empty()) {
        while (root) {
            stk.push(root);
            root = root->left;
        }
        root = stk.top();
        ans.push_back(root->val);
        stk.pop();
        root = root->right;
    }

    return ans;
}
```

```c++
vector<int> postorderTraversal(TreeNode* root) {
    stack<TreeNode*> stk;
    vector<int> ans;
    TreeNode* pre = nullptr;

    while (root || !stk.empty()) {
        while (root) {
            stk.push(root);
            root = root->left;
        }
        root =  stk.top();
        if (root->right && root->right != pre) {
            root = root->right;
        } else {
            stk.pop();
            ans.push_back(root->val);
            pre = root;
            root = nullptr;
        }
    }

    return ans;
}
```
