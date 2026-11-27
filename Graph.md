# 图
## 26.11.27 今日重点：图的存储、DFS与拓扑排序
### 基础知识
图是顶点和边组成，G、V、E

有向图Directed Graph，无向图Undirected Graph

图的存储方式：
- **邻接矩阵**：使用二维数组存储顶点之间是否存在边。适合顶点数量较少、边比较密集的图
- 
```
const int N = 20000;
int graph[N][N];

// 有向边 u → v
graph[u][v] = 1;

// 无向边 u — v
graph[u][v] = 1;
graph[v][u] = 1;
```

- **邻接表**：使用动态数组存储每个顶点引出的边。适合稀疏图

例如：无权有向图和带权有向图
```
vector<vector<int>> graph(n);
graph[u].push_back(v);

vector<vector<pair<int, int>>> graph(n);
graph[u].push_back({v, w});
```

### 题目一：创建带权有向图
核心思路：使用邻接表存储带权有向图，使用pair存储边的终点和权值，**使用sort()对邻接点排序**

```
int n, e;
cin >> n >> e;

vector<vector<pair<int, int>>> graph(n);

// 读入边
while (e--)
{
    int a, b, c;
    cin >> a >> b >> c;

    graph[a].push_back({b, c});
}

// 排序
for (int i = 0; i < n; i++)
{
    sort(graph[i].begin(), graph[i].end());
}

// 输出
for (int i = 0; i < n; i++)
{
    if (graph[i].empty())
        continue;

    cout << i << ":";

    for (auto p : graph[i])
    {
        cout << "(" << i << ","
             << p.first << ","
             << p.second << ")";
    }

    cout << endl;
}
```

pair默认先比较first，再比较second，所以用sort(p.begin(),p.end())就能按从小到大排序

### 题目二：深度优先搜索

对给定的有向图（不一定连通）进行深度优先遍历，图中包含n个顶点，编号为0至n-1。
本题限定在深度优先遍历过程中，如果同时出现多个待访问的顶点，则优先选择编号最小的一个进行访问，
以顶点0为遍历起点。

核心思想：从一个顶点出发，沿着一条路径不断深入，知道没有未访问的邻接点，再回退寻找其他路径。
使用**递归或栈**实现，使用**visited**记录访问状态，防止重复访问。此题要注意连通与不连通图的区别。

```
const int N = 20000;
vector<vector<int>> graph;
vector<bool>visited;
void DFS(int u)
{
	visited[u] = true;
	cout << u << " ";
	for (int v : graph[u])
	{
		if (!visited[v])
			DFS(v);
	}

}

int main()
{
	int n, e;
	cin >> n >> e;
	graph.resize(n);
	visited.resize(n, false);

	while (e--)
	{
		int a, b;
		cin >> a >> b;

		graph[a].push_back(b);
	}
	for (int i = 0; i < n; i++)
		sort(graph[i].begin(), graph[i].end());

	for (int i = 0; i < n; i++)
{
	if (!visited[i])
		DFS(i);
}

	return 0;
}
```

### 题目三：拓扑排序
给定编号为1至n的n篇论文，以及m个引用关系，表示论文论文d中定义的一个名词在论文u中被引用。
现在要对这n篇论文重新排列，排列方案须满足如下要求：
一篇论文引用的名词必须在排在他前面的论文中被定义过。
请编写程序粗略计算都有多少种满足要求的方案，如果无满足要求的方案则输出0，如果有唯一方案则输出1，如果有多种方案则输出2。

**拓扑排序是对有向无环图（DAG）进行的一种线性排序。**

**Kahn算法**：基于入度的拓扑排序。

核心思想：
- 统计所有顶点的入度。
- 将所有入度为 0 的顶点加入队列。
- 从队列取出一个顶点，加入拓扑序列。
- 删除该顶点引出的所有边。
- 被删除边所指向的顶点入度减 1。
- 如果某个顶点入度变为 0，将其加入队列。
- 重复以上过程，直到队列为空。

此题核心：
- 唯一性判断，每次从队列中选择顶点时，如果q.size()>1，将flag设为true，这样能判断拓扑序列是否唯一
- 注意到**入度为0**这个关键点

```
#include<iostream>
#include<algorithm>
#include<climits>
#include<queue>
using namespace std;

const int N = 20000;
vector<vector<int>> graph;
vector<bool>visited;
void DFS(int u)
{
	visited[u] = true;
	cout << u << " ";
	for (int v : graph[u])
	{
		if (!visited[v])
			DFS(v);
	}

}

int main()
{
	int n, m;
	
	while (cin >> n >> m)
	{
		vector<vector<int>>graph(n + 1);
		vector<int>indegree(n + 1, 0);
		queue<int> q;
		while (m--)
		{
			int d, u;
			cin >> d >> u;
			graph[d].push_back(u);
			indegree[u]++;
		}
	
		for (int i = 1; i <= n; i++)
		{
			if (indegree[i] == 0)
				q.push(i);
		}

		int cnt = 0;
		bool flag = false;

		while (!q.empty())
		{
			if (q.size() > 1)
			{
				flag = true;
			}
			int u = q.front();
			q.pop();

			cnt++;

			for (int v : graph[u])
			{
				indegree[v]--;
				if (indegree[v] == 0)
					q.push(v);
			}
		}

		if (cnt < n)
			cout << 0 << endl;
		else if (flag)
			cout << 2 << endl;
		else
			cout << 1 << endl;


	}

	return 0;
}

```



































































