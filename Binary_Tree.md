# 二叉树
## 2026.11.5 今日重点：二叉树基本概念、建树、递归、遍历、查找、删除、序列重建
递归：一棵二叉树可以分解为根结点、左子树和右子树，而左右子树本身又是二叉树。

结点深度：从根结点到当前结点经过的边数。二叉树高度：从根结点到最深叶子结点经过的最大边数。
### 二叉树的结构体定义
```
struct TreeNode
{
  int val;
  TreeNode*left;
  TreeNode*right;
  TreeNode(int x)
  {
    val=x;
    left=nullptr;
    right=nullptr;
  }
}
```
### 先序遍历
```
void Preorder(TreeNode*root)
{
  if(root==nullptr)
    return;
  cout<<root->val;
  Preorder(root->left);
  Preorder(root->right);
}
```
根据带空指针信息的先根序列利用**递归**创建二叉树
```
TreeNode* Create()
{
	int x;
	cin >> x;
	if (x == 0)
		return nullptr;
	TreeNode* root = new TreeNode(x);
	root->left = Create();
	root->right = Create();
	return root;
}
```
若有较大的节点数量现在，还可以利用**指针槽位**建树
```
TreeNode* Create()
{
  int a;
  cin>>a;
  TreeNode*root=new TreeNode(a);
	vector<TreeNode**>slots;
	slots.push_back(&root);
	while (!slots.empty())
	{
		TreeNode** p = slots.back();//获取栈顶指针
		slots.pop_back();
		int x;
		cin >> x;
		if (x == 0)
			*p = nullptr;
		else
		{
			*p = new TreeNode(x);
			slots.push_back(&((*p)->right));
			slots.push_back(&((*p)->left));
		}

	}

}
```

### 中序遍历
```
void Inorder(TreeNode* root)
{
	if (root == nullptr)
		return;
	Inorder(root->left);
	cout << root->val;
	Inorder(root->right);

}
```
### 后根遍历
```
void Postorder(TreeNode* root)
{
    if (root == nullptr)
        return;

    Postorder(root->left);
    Postorder(root->right);
    cout << root->val;
}
```
### 求二叉树的高度
```
int Height(TreeNode* root)
{
	if (root == nullptr)
		return -1;
	return max(Height(root->left), Height(root->right)) + 1;

}
```
### 二叉树的空间释放
按照后根顺序释放
```
void Destroy(TreeNode* root)
{
    if (root == nullptr)
        return;

    Destroy(root->left);
    Destroy(root->right);

    delete root;
}
```
### 查找指定节点及其父节点
```
bool Find(TreeNode* root, int x,
          TreeNode* parent,       //普通指针参数，并不能修改
          TreeNode*& target,          //指针的引用，允许递归函数直接修改外部的target指针变量
          TreeNode*& father)
{
    if (root == nullptr)
        return false;

    if (root->val == x)
    {
        target = root;
        father = parent;
        return true;
    }

    if (Find(root->left, x, root, target, father))
        return true;

    if (Find(root->right, x, root, target, father))
        return true;

    return false;
}
```
找到父节点的val值，也是利用相似的递归
### 删除指定节点及以此节点为根的子树
```
bool DeleteSubtree(TreeNode*& root, int x)        //采用指针的引用，能够修改root变量
{
    if (root == nullptr)
        return false;

    if (root->val == x)
    {
        Destroy(root);
        root = nullptr;
        return true;
    }

    if (DeleteSubtree(root->left, x))
        return true;

    if (DeleteSubtree(root->right, x))
        return true;

    return false;
}
```
### 根据中根序列和后根序列重建二叉树
后根序列的最后一个结点一定是根结点；中根序列中根节点左边是左子树，右边是右子树。
多组输入可以这样写:
```
string post, in;
while (getline(cin, post) && getline(cin, in))
{
    // 处理一组数据
}
//使用getline函数处理多组数据，或者直接cin>>post>>in;
```

核心递归代码：

```
TreeNode* Build(string& post, string& in,
    int pl, int pr, int il, int ir, bool& valid)
{
    if (!valid)
        return nullptr;

    if (pl > pr && il > ir)
        return nullptr;

    if (pl > pr || il > ir)
    {
        valid = false;
        return nullptr;
    }

    if (pr - pl != ir - il)
    {
        valid = false;
        return nullptr;
    }

    char rootVal = post[pr];

    int k = il;

    while (k <= ir && in[k] != rootVal)
        k++;

    if (k > ir)
    {
        valid = false;
        return nullptr;
    }

    int leftSize = k - il;

    TreeNode* root = new TreeNode(rootVal);

    root->left = Build(post, in,
        pl, pl + leftSize - 1,
        il, k - 1, valid);

    root->right = Build(post, in,
        pl + leftSize, pr - 1,
        k + 1, ir, valid);

    if (!valid)
    {
        Destroy(root);
        return nullptr;
    }

    return root;
}
```
## 26.11.10 今日重点：二叉树中的递归、树的高度、双指针递归、镜像判断、全局变量
递归可以根据题目需要决定是否接收递归返回值，如果函数本身不是void类型的，若题目不需要也可以不接收返回值

### LeetCode 94:二叉树的中序遍历
给定一个二叉树的根节点 root，返回它的中序遍历结果。

解题思路：**DFS递归**，使用一个vector<int>保存遍历结果，通过辅助函数递归访问左右子树。或者通过**栈**

执行顺序：
- 判断当前节点是否为空
- 递归遍历左子树
- 将当前节点的值加入数组
- 递归遍历右子树
- 返回遍历结果
```
class Solution
{
public:
    vector<int> order;

    void inorder(TreeNode* root)
    {
        if (root == nullptr)
            return;

        inorder(root->left);

        order.push_back(root->val);

        inorder(root->right);
    }

    vector<int> inorderTraversal(TreeNode* root)
    {
        order.clear();
        inorder(root);
        return order;
    }
};
```
如果数组order的长度不固定，就不需要初始的时候写成order(100,0),后续有需要添加的话可以通过order.push_back(x)

### LeetCode 104：二叉树的最大深度
给定一个二叉树的根节点 root，返回该树的最大深度。
最大深度是从根节点到最远叶子节点的最长路径上的节点数量。

解题思路：采用 DFS 递归。
对于每个节点，分别计算其左子树和右子树的最大深度，取两者较大值，再加上当前节点本身。
```
int maxDepth(TreeNode* root)
{
    if (root == nullptr)
        return 0;

    int left = maxDepth(root->left);
    int right = maxDepth(root->right);

    return 1 + max(left, right);
}
```
### LeetCode 226：翻转二叉树
给定一棵二叉树的根节点 root，将整棵二叉树翻转，并返回根节点。
翻转要求：交换每个节点的左子树和右子树。

解题思路:
采用 DFS 递归。
核心操作是交换当前节点的左右孩子指针，然后递归翻转左右子树。

```
class Solution
{
public:
    TreeNode* invertTree(TreeNode* root)
    {
        if (root == nullptr)
            return nullptr;

        TreeNode* temp = root->left;

        root->left = root->right;
        root->right = temp;

        invertTree(root->left);
        invertTree(root->right);

        return root;
    }
};
```
这里利用递归的时候就没有接收返回值

### LeetCode 101：对称二叉树
给定一棵二叉树的根节点 root，判断它是否轴对称。
对称的本质：左子树和右子树互为镜像。

解题思路：
采用 DFS 递归，使用两个指针同时比较左右子树。
```
class Solution
{
public:
    bool isMirror(TreeNode* left, TreeNode* right)
    {
        if (left == nullptr && right == nullptr)
            return true;

        if (left == nullptr || right == nullptr)
            return false;

        if (left->val != right->val)
            return false;

        return isMirror(left->left, right->right)
            && isMirror(left->right, right->left);
    }

    bool isSymmetric(TreeNode* root)
    {
        if (root == nullptr)
            return true;

        return isMirror(root->left, root->right);
    }
};
```

### LeetCode 543：二叉树的直径
给定一棵二叉树，计算其直径。
二叉树的直径是任意两个节点之间最长路径的边数。
注意：最长路径不一定经过根节点。

解题思路:
采用 DFS 递归。
利用第104题的思路计算每个节点的左右子树最大深度。
对于每个节点，计算经过该节点的路径长度：
当前节点的直径 = 左子树深度 + 右子树深度

最重要的是：使用**全局变量ans保存目前找到的最大直径**
```
class Solution
{
public:
    int ans = 0;

    int Depth(TreeNode* root)
    {
        if (root == nullptr)
            return 0;

        int left = Depth(root->left);
        int right = Depth(root->right);

        ans = max(ans, left + right);

        return 1 + max(left, right);
    }

    int diameterOfBinaryTree(TreeNode* root)
    {
        Depth(root);
        return ans;
    }
};
```

## 26.11.19 今日重点：DFS、BFS、二叉搜索树(BST)、层序遍历(BFS+queue)

### 基础知识
**二叉搜索树（BST）**：
- 左子树所有结点的值小于根节点
- 右子树所有结点的值大于根节点
- 左右子树也必须满足BST性质
- BST的中序遍历结果**严格递增**

### Leetcode 108:将有序数组转换为二叉搜索树
题目给定一个升序数组，要求构造高度平衡的二叉搜索树。

**核心思想：分治 + 递归。**

解题思路：
选择数组中间元素作为根节点。
中间元素左侧部分构造左子树。
中间元素右侧部分构造右子树。
递归执行上述过程。

```
class Solution
{
public:
	TreeNode* build(vector<int>& nums, int left, int right)
	{
		if (left > right)
			return nullptr;
		int mid = left + (right - left) / 2;
		TreeNode* root = new TreeNode(nums[mid]);
		root->left = build(nums, left, mid - 1);
		root->right = build(nums, mid + 1, right);

		return root;
	}
	TreeNode* sortedArrayToBST(vector<int>& nums)
	{
		return build(nums, 0, nums.size() - 1);
	}
};
```

### Leetcode 98:验证二叉搜索树
判断是否为二叉搜索树。

不能仅仅比较当前节点和左右孩子。
因为某个节点不仅需要满足父节点的约束，还必须满足所有祖先节点的约束。

**核心思想：DFS + 上下界约束。**

```
class Solution
{
public:
	bool check(TreeNode* root, long long lower, long long upper)
	{
		if (root == nullptr)
			return true;
		if (root->val <= lower || root->val >= upper)
			return false;

		bool left = check(root->left, lower, root->val);
		bool right = check(root->right, root->val, upper);

		return (left && right);
	}
	bool isVaildBST(TreeNode* root)
	{
		return check(root, LLONG_MIN, LLONG_MAX);
	}
		

};
```
还可以采用**中序遍历+判断是否严格递增**
```
class Solution {
public:
    long long pre = LLONG_MIN;

    bool isValidBST(TreeNode* root) {
        if (root == nullptr)
            return true;

        if (!isValidBST(root->left))
            return false;

        if (root->val <= pre)
            return false;

        pre = root->val;

        return isValidBST(root->right);
    }
};
```
### LeetCode 230:二叉搜索树中第K小的元素
由于 BST 中序遍历结果严格递增，因此第 K 个访问的节点就是第 K 小的元素。

**核心思想：中序遍历 + 计数。**

方法一：中序遍历+vector
```
class Solution {
public:
    vector<int> order;

    void Order(TreeNode* root) {
        if (root == nullptr)
            return;

        Order(root->left);
        order.push_back(root->val);
        Order(root->right);
    }

    int kthSmallest(TreeNode* root, int k) {
        order.clear();
        Order(root);

        return order[k - 1];
    }
};
```
方法二：中序遍历+计数（相比方法一有优化，找到答案后即可提前结束递归）
```
class Solution {
public:
    int count = 0;
    int ans = 0;

    void inorder(TreeNode* root, int k) {
        if (root == nullptr || count >= k)
            return;

        inorder(root->left, k);

        if (count >= k)
            return;

        count++;

        if (count == k) {
            ans = root->val;
            return;
        }

        inorder(root->right, k);
    }

    int kthSmallest(TreeNode* root, int k) {
        count = 0;
        ans = 0;

        inorder(root, k);
        return ans;
    }
};
```

### Leetcode 114:二叉树展开为链表
要求将二叉树展开为符合前序遍历顺序的单链表。
所有节点的 left 指针必须为 nullptr，right 指针连接下一个节点。

**核心思想：递归 + 子树拼接。**

方法一：递归展开+拼接
```
class Solution {
public:
    void flatten(TreeNode* root) {
        if (root == nullptr)
            return;

        TreeNode* temp = root->right;

        flatten(root->left);
        flatten(root->right);

        root->right = root->left;
        root->left = nullptr;

        TreeNode* cur = root;

        while (cur->right != nullptr)
            cur = cur->right;

        cur->right = temp;
    }
};
```
方法二：反向前序遍历
```
class Solution
{
public:
	TreeNode* pre = nullptr;
	void flatten(TreeNode* root)
	{
		if (root == nullptr)
			return;
		flatten(root->right);
		flatten(root->left);
		root->right = pre;
		root->left = nullptr;
		pre = root; //pre始终指向已经处理好的链表头部

	}

};
```
## 26.11.25 今日重点：并查集DSU、哈夫曼编码、哈夫曼树
### 基础知识
#### 并查集

并查集是一种用于处理集合合并和集合查询的数据结构。

它主要解决两个问题：
判断两个元素是否属于同一个集合。
将两个不同的集合合并成一个集合。

核心数据结构：使用一个数组 parent[] 记录每个节点的父节点，初始化时，每个节点都是独立的集合；Find：查找根节点这里使用了路径压缩；Union：合并两个集合。

#### 哈夫曼树与哈夫曼编码

哈夫曼树是一种带权路径长度最短的二叉树。

核心思想：每次从当前所有节点中选择权值最小的两个节点进行合并,合并后的新节点权值等于两个子节点权值之和，再放回集合中，重复这个过程，直到只剩下一个节点。
这是一个典型的贪心算法。

 **优先队列与小根堆**
C++默认优先队列：默认为**大根堆**，堆顶元素最大
```
priority_queue<int> q;
```
哈夫曼算法需要用小根堆:
```
priority_queue<int, vector<int>, greater<int>> q;
```
注意：堆并不是完全排序的结构，只保证堆顶元素是当前最大值或最小值。

#### 哈夫曼编码
从根节点出发：
- 向左走，记录 0。
- 向右走，记录 1。

到达叶子节点时，得到当前字符的编码。

哈夫曼树的**带权路径长度**：WPL=w*l（权值*对应编码的长度）

### 并查集：判断两个罪犯是否属于同一个帮派，并统计帮派数量

题目核心：
给出若干罪犯之间的帮派关系，需要回答：
两个罪犯是否属于同一个帮派？
城市中一共有多少个帮派？

解题思路：
将每个罪犯看成一个节点，将属于同一个帮派的关系看成集合合并操作。
根节点的数量就等于集合的数量。

```
const int N = 1005;
int parent[N];

void Init(int n)
{
    for (int i = 1; i <= n; i++)
        parent[i] = i;
}

int Find(int x)
{
    if (parent[x] == x)
        return x;

    return parent[x] = Find(parent[x]);
}

void Union(int x, int y)
{
    int fx = Find(x);
    int fy = Find(y);

    if (fx != fy)
        parent[fx] = fy;
}

int main()
{
    int n, m;
    cin >> n >> m;

    Init(n);

    for (int i = 0; i < m; i++)
    {
        int x, y;
        cin >> x >> y;
        Union(x, y);
    }

    // 判断两个节点是否属于同一个集合
    int a, b;
    cin >> a >> b;

    if (Find(a) == Find(b))
        cout << "YES" << endl;
    else
        cout << "NO" << endl;

    // 统计集合数量
    int cnt = 0;
    for (int i = 1; i <= n; i++)
    {
        if (Find(i) == i)
            cnt++;
    }

    cout << cnt << endl;

    return 0;
}
```

**Init、Find、Union是并查集的完整模板，尤其是Union这里,一定要用fx=Find(x),而不是fx=parent[x]**

### 哈夫曼题目：房间拆分的最小费用
一个面积为 S 的房间，每次拆分时需要支付 S 的费用。
例如，将面积为 200 的房间拆分成面积为 80、70、50 的三个房间。
可以先将 200 拆分为 120 和 80，费用为 200；再将 120 拆分为 70 和 50，费用为 120。
要求计算最小总费用。

```
priority_queue<int, vector<int>, greater<int>> q;

for (int i = 0; i < n; i++)
{
    int x;
    cin >> x;
    q.push(x);
}

long long ans = 0;

while (q.size() > 1)
{
    int a = q.top();
    q.pop();

    int b = q.top();
    q.pop();

    int sum = a + b;

    ans += sum;

    q.push(sum);
}

cout << ans << endl;
```

### 哈夫曼题目二：哈夫曼编码与解码（难）
给定 n 个字符及其对应权值，构造哈夫曼树，并完成：

求最优带权编码长度。

按输入顺序输出每个字符的哈夫曼编码。

根据给定的 01 字符串进行解码。

本题存在特殊规则：

权值小的节点优先。

权值相同时，子树中最小字符较小的节点优先。

每次合并时，较小节点必须放在左子树。

左边编码为 0，右边编码为 1。

思路：使用结构体表示哈夫曼树，自定义比较器，用于定义优先队列；DFS生成编码并记录在全局变量中

```
struct Node
{
    long long weight;
    char ch;
    char minChar;     //当前子树的最小节点

    Node* left;
    Node* right;

    Node(long long w, char c)
    {
        weight = w;
        ch = c;
        minChar = c;
        left = nullptr;
        right = nullptr;
    }
};

struct Compare
{
    bool operator()(Node* a, Node* b) const
    {
        if (a->weight != b->weight)
            return a->weight > b->weight;
//a->weight > b->weight，使权值较小的节点优先出现在堆顶。
        return a->minChar > b->minChar;
    }
};

```

构建哈夫曼树：
```
while (q.size() > 1)
{
    Node* a = q.top();
    q.pop();

    Node* b = q.top();
    q.pop();

    Node* p = new Node(a->weight + b->weight, '\0');

    p->minChar = min(a->minChar, b->minChar);

    p->left = a;
    p->right = b;

    q.push(p);
}
```

DFS生成编码：
```
string code[128];
long long totalLength = 0;

void getCode(Node* root, string path)
{
    if (root == nullptr)
        return;

    if (root->left == nullptr && root->right == nullptr)
    {
        code[(unsigned char)root->ch] = path;

        totalLength += 1LL * root->weight * path.size();

        return;
    }

    getCode(root->left, path + "0");
    getCode(root->right, path + "1");
}
```

totalLength += 1LL * root->weight * path.size();

含义：
当前字符对总编码长度的贡献 = 字符权值 × 编码长度。
1LL 表示使用 long long 类型参与乘法，避免先进行 int 乘法而发生溢出。

解码：
```
Node* p = root;

for (char bit : s)
{
    if (bit == '0')
        p = p->left;
    else
        p = p->right;

    if (p->left == nullptr && p->right == nullptr)
    {
        cout << p->ch;
        p = root;
    }
}

cout << endl;
```








