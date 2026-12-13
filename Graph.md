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
给定编号为1至n的n篇论文，以及m个引用关系，表示论文中定义的一个名词在论文u中被引用。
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

## 26.12.7 今日重点：图的存储、最短路径与拓扑排序
### 基础知识
- 无权图，求最少经过多少条边：BFS
- 所有边权非负，求单源最短路径：Dijkstra
- 存在负权边，没有负权回路：Bellman-Ford
- 顶点数量较少，求任意两点最短路径：Floyd
- 有向无环图，求最长路径或最短路径：拓扑排序+动态规划

**邻接矩阵**：用二维数组表示边（适合稠密图，顶点较少的图）  
```
vector<vector<int>> graph(n+1,vector<int>(n+1,INF));
```

**邻接表**：
```
vector<vector<pair<int,int>> graph(n+1);
```
添加一条有向边： graph[u].push_back({v,w});

- 使用Dijkstra + 优先队列，常用邻接表
- 使用Floyd，使用邻接矩阵

**最短路径问题如何选择算法**：
- 从一个起点到其他所有点的最短距离：Dijkstra
- 任意两点之间的最短距离：Floyd

**Dijkstra**核心思想：

起点距离初始化为 0，其他点初始化为无穷大
；每次从未确定的节点中，选择当前距离最小的节点
；用这个节点去更新它的邻接点；重复。

**Floyd**核心思想：

尝试让每个顶点k都作为中间点，哦按段：i->k->j是否比当前i->j更短

### AOE网关键活动
给定一个带权有向图，表示一个工程的活动安排；若工程中存在环，输出"unworkable project"，不存在环则求最短完成时间，找出所有的关键活动并按照起点编号、终点编号升序输出

AOE网+拓扑排序+关键路径

**AOE网**特点：
- 有向图
- 有权值
- 有向无环图（DAG）
- 边表示活动，权值表示活动持续时间

ve和vl数组：ve表示事件最早发生时间，如果事件i有多个前置事件，必须等所有前置活动完成；vl是事件最晚发生时间，
表示在不影响工程按期完成的前提下，最晚什么时候发生，**逆向计算**取最小值。如果说最晚发生时间和最早发生时间相同，说明是**关键活动**

```
const long long INF = LLONG_MAX / 4;

struct Edge
{
    int to;
    int w;
};

int main()
{
    int n, e;

    while (cin >> n >> e)
    {
        vector<vector<Edge>> graph(n + 1);
        vector<int> indegree(n + 1, 0);

        for (int i = 0; i < e; i++)
        {
            int u, v, w;
            cin >> u >> v >> w;

            graph[u].push_back({v, w});
            indegree[v]++;
        }

        vector<long long> ve(n + 1, 0);
        vector<long long> vl(n + 1, INF);

        queue<int> q;
        vector<int> topo;

        for (int i = 1; i <= n; i++)
        {
            if (indegree[i] == 0)
                q.push(i);
        }

        // 拓扑排序，同时计算 ve
        while (!q.empty())
        {
            int u = q.front();
            q.pop();

            topo.push_back(u);

            for (auto edge : graph[u])
            {
                int v = edge.to;
                int w = edge.w;

                ve[v] = max(ve[v], ve[u] + w);

                indegree[v]--;

                if (indegree[v] == 0)
                    q.push(v);
            }
        }

        // 判断是否有环
        if ((int)topo.size() != n)
        {
            cout << "unworkable project" << endl;
            continue;
        }

        // 求工程完成时间
        long long projectTime = 0;

        for (int i = 1; i <= n; i++)
        {
            if (graph[i].empty())
            {
                projectTime = max(projectTime, ve[i]);
                vl[i] = projectTime;
            }
        }

        // 逆拓扑序计算 vl
        for (int i = n - 1; i >= 0; i--)
        {
            int u = topo[i];

            for (auto edge : graph[u])
            {
                int v = edge.to;
                int w = edge.w;

                vl[u] = min(vl[u], vl[v] - w);
            }
        }

        // 找出关键活动
        vector<pair<int, int>> critical;

        for (int u = 1; u <= n; u++)
        {
            for (auto edge : graph[u])
            {
                int v = edge.to;
                int w = edge.w;

                if (ve[u] == vl[v] - w)
                {
                    critical.push_back({u, v});
                }
            }
        }

        sort(critical.begin(), critical.end());

        cout << projectTime << endl;

        for (auto p : critical)
        {
            cout << p.first << " " << p.second << endl;
        }
    }

    return 0;
}
```

### 仓库选址
定 n 个城市和 e 条道路。
城市之间的道路是双向的，每条道路有一个权值，表示两个城市之间的距离。

要求：
求出每个城市到其他所有城市的最短距离。
计算每个城市到其他所有城市的最短距离之和。
选择总距离最小的城市作为仓库。
如果多个城市的总距离相同，选择编号最小的城市。

无向带权图+全源最短路径+最小化距离总和问题

```
const long long INF = LLONG_MAX / 4;

int main()
{
    int n, e;

    while (cin >> n >> e)
    {
        vector<vector<long long>> dist(
            n + 1,
            vector<long long>(n + 1, INF)
        );

        // 自己到自己的距离为 0
        for (int i = 1; i <= n; i++)
        {
            dist[i][i] = 0;
        }

        // 读入无向边
        for (int i = 0; i < e; i++)
        {
            int u, v;
            long long w;

            cin >> u >> v >> w;

            // 如果两个城市之间有多条道路，保留较短的
            dist[u][v] = min(dist[u][v], w);
            dist[v][u] = min(dist[v][u], w);
        }

        // Floyd
        for (int k = 1; k <= n; k++)
        {
            for (int i = 1; i <= n; i++)
            {
                for (int j = 1; j <= n; j++)
                {
                    if (dist[i][k] != INF &&
                        dist[k][j] != INF)
                    {
                        dist[i][j] = min(
                            dist[i][j],
                            dist[i][k] + dist[k][j]
                        );
                    }
                }
            }
        }

        // 寻找距离总和最小的城市
        long long minSum = INF;
        int answer = -1;

        for (int i = 1; i <= n; i++)
        {
            long long sum = 0;
            bool reachable = true;

            for (int j = 1; j <= n; j++)
            {
                if (dist[i][j] == INF)
                {
                    reachable = false;
                    break;
                }

                sum += dist[i][j];
            }

            if (reachable && sum < minSum)
            {
                minSum = sum;
                answer = i;
            }
        }

        cout << answer << endl;
    }

    return 0;
}
```

### 最短路径，并且最短距离相同时边数最少

给定一个正权有向图。
输入包含：
n 个顶点,
e 条有向边,
每条边包含起点、终点和权值,
给定起点 s 和终点 t。
求 s 到 t 的最短距离，
如果存在多条最短距离相同的路径，选择经过边数最少的路径，
输出最终路径。

单源最短路径+次级优化目标+路径还原

本题dijkstra算法有更新，增加cnt[]数组，表示当前路径经过的边数，以及如果要知道经过了哪些顶点，还可以在定义结构体的时候加上pre，能够还原路径。

```
const long long INF = LLONG_MAX / 4;

struct Node
{
    long long dist;
    int cnt;
    int u;
};

struct cmp
{
    bool operator()(Node a, Node b)
    {
        if (a.dist != b.dist)
            return a.dist > b.dist;

        return a.cnt > b.cnt;
    }
};

struct Edge
{
    int to;
    int w;
};

int main()
{
    int n, e, s, t;
    cin >> n >> e >> s >> t;

    vector<vector<Edge>> graph(n + 1);

    for (int i = 0; i < e; i++)
    {
        int u, v, w;
        cin >> u >> v >> w;

        // 有向图，只添加一次
        graph[u].push_back({v, w});
    }

    vector<long long> dist(n + 1, INF);
    vector<int> cnt(n + 1, INT_MAX);
    vector<int> pre(n + 1, -1);

    priority_queue<Node, vector<Node>, cmp> pq;

    dist[s] = 0;
    cnt[s] = 0;

    pq.push({0, 0, s});

    while (!pq.empty())
    {
        Node cur = pq.top();
        pq.pop();

        long long d = cur.dist;
        int c = cur.cnt;
        int u = cur.u;

        // 跳过过期状态
        if (d != dist[u] || c != cnt[u])
            continue;

        for (auto edge : graph[u])
        {
            int v = edge.to;
            int w = edge.w;

            long long newDist = dist[u] + w;
            int newCnt = cnt[u] + 1;

            if (newDist < dist[v] ||
                (newDist == dist[v] && newCnt < cnt[v]))
            {
                dist[v] = newDist;
                cnt[v] = newCnt;
                pre[v] = u;

                pq.push({dist[v], cnt[v], v});
            }
        }
    }

    if (dist[t] == INF)
    {
        cout << "No path" << endl;
        return 0;
    }

    // 输出最短距离和最少边数
    cout << dist[t] << endl;
    cout << cnt[t] << endl;

    // 还原路径
    vector<int> path;
    int cur = t;

    while (cur != -1)
    {
        path.push_back(cur);
        cur = pre[cur];
    }

    reverse(path.begin(), path.end());

    for (int x : path)
    {
        cout << x << " ";
    }

    cout << endl;

    return 0;
}

```
注：以上为本题代码主体，非完整内容

### 公交+轻轨，最多乘坐一站轻轨
有 n 个站点，其中：
s 是学校所在站点，
t 是火车站所在站点，
站点之间存在公交线路和轻轨线路。
公交线路有 m 条，轻轨线路有 k 条。可以只乘坐公交，
也可以在公交路线中使用一条轻轨线路，
最多乘坐一条轻轨线路，
如果乘坐轻轨和纯公交所需时间相同，则优先选择纯公交；
如果多个轻轨方案的时间相同，则选择换乘站编号最小的方案。

带有特殊路线选择的最短路径问题

思路：使用Dijkstra算法，分别用正向、逆向在公交图上求一次从顶点s到顶点t、从顶点t到顶点s的最短路径，然后枚举轻轨路线，逐个替换其中某条路，关键是：dist1[i]+w+dist2[i] 最短

```
const long long INF = LLONG_MAX / 4;

struct Node
{
    long long dist;
    int u;
};

struct cmp
{
    bool operator()(Node a, Node b)
    {
        return a.dist > b.dist;
    }
};

vector<long long> Dijkstra(
    const vector<vector<pair<int, int>>>& graph,
    int start,
    int n)
{
    vector<long long> dist(n + 1, INF);

    priority_queue<Node, vector<Node>, cmp> pq;

    dist[start] = 0;
    pq.push({0, start});

    while (!pq.empty())
    {
        Node cur = pq.top();
        pq.pop();

        long long d = cur.dist;
        int u = cur.u;

        // 跳过过期状态
        if (d != dist[u])
            continue;

        for (auto edge : graph[u])
        {
            int v = edge.first;
            int w = edge.second;

            long long newDist = dist[u] + w;

            if (newDist < dist[v])
            {
                dist[v] = newDist;
                pq.push({dist[v], v});
            }
        }
    }

    return dist;
}

int main()
{
    int n, s, t;

    while (cin >> n >> s >> t)
    {
        // 建立公交图
        int m;
        cin >> m;

        vector<vector<pair<int, int>>> graph1(n + 1);

        for (int i = 0; i < m; i++)
        {
            int a, b, c;
            cin >> a >> b >> c;

            graph1[a].push_back({b, c});
            graph1[b].push_back({a, c});
        }

        // 建立轻轨图
        int k;
        cin >> k;

        vector<vector<pair<int, int>>> graph2(n + 1);

        for (int i = 0; i < k; i++)
        {
            int x, y, z;
            cin >> x >> y >> z;

            graph2[x].push_back({y, z});
            graph2[y].push_back({x, z});
        }

        // 两次 Dijkstra
        vector<long long> dist1 = Dijkstra(graph1, s, n);
        vector<long long> dist2 = Dijkstra(graph1, t, n);

        // 初始答案：纯公交
        long long ans = dist1[t];

        // K = 0 表示不乘坐轻轨
        int K = 0;

        // 枚举所有轻轨边
        for (int i = 1; i <= n; i++)
        {
            for (auto edge : graph2[i])
            {
                int point = edge.first;
                int weight = edge.second;

                // 公交路线不可达，跳过
                if (dist1[i] == INF || dist2[point] == INF)
                    continue;

                // 公交到 i + 轻轨到 point + 公交到 t
                long long temp =
                    dist1[i] + weight + dist2[point];

                if (temp < ans)
                {
                    ans = temp;
                    K = i;
                }
                else if (temp == ans && K != 0 && i < K)
                {
                    K = i;
                }
            }
        }

        // 输出
        if (ans == INF)
        {
            cout << -1 << endl;
            cout << "no metro" << endl;
        }
        else
        {
            cout << ans << endl;

            if (K == 0)
                cout << "no metro" << endl;
            else
                cout << K << endl;
        }
    }

    return 0;
}
```

### 总结Dijkstra模板
给定一个带权图和起点s，求s到其他所有顶点的最短距离

```
const long long INF = LLONG_MAX / 4;

struct Node
{
    long long dist;
    int u;
};

struct cmp
{
    bool operator()(Node a, Node b)
    {
        return a.dist > b.dist;
    }
};

vector<long long> Dijkstra(
    const vector<vector<pair<int, int>>>& graph,
    int start,
    int n)
{
    vector<long long> dist(n + 1, INF);

    priority_queue<Node, vector<Node>, cmp> pq;

    dist[start] = 0;
    pq.push({0, start});

    while (!pq.empty())
    {
        Node cur = pq.top();
        pq.pop();

        long long d = cur.dist;
        int u = cur.u;

        if (d != dist[u])
            continue;

        for (auto edge : graph[u])
        {
            int v = edge.first;
            int w = edge.second;

            long long newDist = dist[u] + w;

            if (newDist < dist[v])
            {
                dist[v] = newDist;
                pq.push({dist[v], v});
            }
        }
    }

    return dist;
}
```

## 26.12.11 今日重点：最短路、强连通分量、最小生成树

**强连通分量SCC**:一个有向图中，如果一组节点内部任意两个节点都能互相到达，那么这组节点就是一个强连通分量。

**Tarjan算法**是求SCC的静待你算法，需要掌握四个核心变量：
- dfn[u]:节点u第一次被DFS访问的时间；
- low[u]：u能够追溯到的最早结点的dfn值；
- st:DFS过程中维护的栈；
- inStack[u]:判断u是否仍在栈中

**最小生成树MST**：对于一个连通无向带权图，需要让所有节点连通，不能出现环，总边权必须最小，满足这些条件的树就是MST

**Kruskal算法**：按照边权从小到大的排序，依次选择不会形成环的边。

具体步骤：

1. 将所有边按照权值从小到大排序。
3. 初始化并查集，每个节点单独属于一个集合。
4. 从小到大遍历每条边。
5. 如果边的两个端点属于不同集合，就选择这条边，并合并两个集合。
6. 如果属于同一个集合，就跳过这条边，因为选择它会形成环。
7. 当选出的边达到 \(V-1\) 条时结束。

并查集DSU：一种用来维护集合关系的数据结构。要注意**路径压缩**




### 最短路径问题
题目描述：
有 \(n\) 座城堡，编号为  \(1 ~ n\)，城堡之间有 \(m\) 条双向道路。
从城堡 \(s\) 出发，前往城堡 \(t\)，每条道路都有一个通行时间。
现在有一根魔法棒，最多可以使用一次，使用后可以让一条道路瞬间通过，不需要花费时间。
请你求出从 \(s\) 到 \(t\) 的最短时间，以及使用魔法棒时所经过的道路起点城堡编号 \(k\)。
如果有多种方案能得到相同的最短时间，输出编号最小的 \(k\)。
保证从 \(s\) 可以到达 \(t\)。

带权无向图+最短路径+最多一次特殊操作，应考虑Dijkstra

核心思路：
首先，假设魔法棒用在道路 \(k\rightarrow v\) 上。
那么整个路线可以分成三部分：
- 从起点 \(s\) 正常走到 \(k\)。
- 使用魔法棒，从 \(k\) 瞬间到达 \(v\)。
- 从 \(v\) 正常走到终点 \(t\)。

因此总时间为：
\[
dist_s[k]+0+dist_t[v]
\]

**Dijkstra最易错点**:没有使用**优先队列**，优先队列中取出的距离可能已经过期，需要用 if (d != dist[u]) continue;

### 集团公司分组---强连通分量SCC
有 \(n\) 家集团公司，这些公司之间存在有向关系。
每家公司都有一个名单，记录了它能够直接联系的其他公司。
现在需要将所有公司划分成若干个组，要求：
同一个组内任意两家公司都能够互相到达。
也就是说，对于同一个组内的任意两家公司 A 和 B：
- A 能够到达 B。
- B 也能够到达 A。
每家公司只能属于一个组。
请问最少需要划分多少个组？

有向图+SCC+**Tarjan算法**

```

const int MAXN = 100005;
vector<int> graph[MAXN];

int dfn[MAXN];
int low[MAXN];
bool inStack[MAXN];

stack<int> st;

int timer = 0;
int sccCount = 0;

void tarjan(int u)
{
    // 初始化时间戳
    dfn[u] = low[u] = ++timer;

    // 入栈
    st.push(u);
    inStack[u] = true;

    for (int v : graph[u])
    {
        // 情况一：v 没有访问过
        if (!dfn[v])
        {
            tarjan(v);
            low[u] = min(low[u], low[v]);
        }
        // 情况二：v 已访问且仍在栈中
        else if (inStack[v])
        {
            low[u] = min(low[u], dfn[v]);
        }
    }

    // 找到一个 SCC 的根节点
    if (dfn[u] == low[u])
    {
        sccCount++;

        while (true)
        {
            int x = st.top();
            st.pop();

            inStack[x] = false;

            if (x == u)
                break;
        }
    }
}

int main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;

    for (int i = 1; i <= n; i++)
    {
        int v;

        while (cin >> v && v != 0)
        {
            graph[i].push_back(v);
        }
    }

    // 可能存在多个互不连通的部分
    for (int i = 1; i <= n; i++)
    {
        if (!dfn[i])
        {
            tarjan(i);
        }
    }

    cout << sccCount << '\n';

    return 0;
}
```

### 公寓网络布线---最小生成树
有 \(n\) 个房间，编号为 \(0\sim n-1\)。
每个房间可以通过以下两种方式获得网络：

1. 在房间内安装路由器，安装费用为 \(r_i\)。

2. 将房间与另一个已经联网的房间通过网线连接，连接费用为 \(f_{ij}\)。

现在给定各房间安装路由器的费用，以及房间之间铺设网线的费用。
请设计一种方案，使所有房间都能够联网，并且总费用最小。

**最小生成树MST+Kruskal+并查集DSU**

普通最小生成树只考虑节点之间的边，而这里的路由器安装费用也需要参与比较。
因此需要进行一个巧妙的建图操作：**增加一个虚拟节点**，路由器安装费用和网线铺设费用，全部转化成图中的边权。

并查集的操作：初始化、查找根节点+路径压缩、按大小合并
```
void init(int n)
{
    fa.resize(n);
    sz.assign(n, 1);

    for (int i = 0; i < n; i++)
        fa[i] = i;
}
int find(int x)
{
    if (fa[x] != x)
        fa[x] = find(fa[x]);

    return fa[x];
}
void unite(int u, int v)
{
    int fu = find(u);
    int fv = find(v);

    if (fu == fv)
        return;

    if (sz[fu] < sz[fv])
        swap(fu, fv);

    fa[fv] = fu;
    sz[fu] += sz[fv];
}
```
这里的sz集合表示以某个根节点为代表的集合大小

完整代码：
```
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

struct Edge
{
    int u, v;
    long long w;
};

vector<int> fa;
vector<int> sz;

// 并查集初始化
void init(int n)
{
    fa.resize(n);
    sz.assign(n, 1);

    for (int i = 0; i < n; i++)
    {
        fa[i] = i;
    }
}

// 查找根节点 + 路径压缩
int find(int x)
{
    if (fa[x] != x)
    {
        fa[x] = find(fa[x]);
    }

    return fa[x];
}

// 按集合大小合并
void unite(int u, int v)
{
    int fu = find(u);
    int fv = find(v);

    if (fu == fv)
        return;

    if (sz[fu] < sz[fv])
    {
        swap(fu, fv);
    }

    fa[fv] = fu;
    sz[fu] += sz[fv];
}

// 边权从小到大排序
bool cmp(Edge a, Edge b)
{
    return a.w < b.w;
}

int main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, e;
    cin >> n >> e;

    vector<Edge> edges;

    // 虚拟节点编号为 n
    // 路由器安装费用转化成边权
    for (int i = 0; i < n; i++)
    {
        long long r;
        cin >> r;

        edges.push_back({n, i, r});
    }

    // 读取房间之间的网线费用
    for (int i = 0; i < e; i++)
    {
        int u, v;
        long long w;

        cin >> u >> v >> w;

        edges.push_back({u, v, w});
    }

    // 按边权从小到大排序
    sort(edges.begin(), edges.end(), cmp);

    // n 个房间 + 1 个虚拟节点
    init(n + 1);

    long long ans = 0;
    int cnt = 0;

    // Kruskal
    for (const Edge& edge : edges)
    {
        int fu = find(edge.u);
        int fv = find(edge.v);

        // 两个端点不在同一个集合
        if (fu != fv)
        {
            unite(fu, fv);

            ans += edge.w;
            cnt++;

            // 一共 n+1 个节点，MST 需要 n 条边
            if (cnt == n)
                break;
        }
    }

    cout << ans << '\n';

    return 0;
}
```

### 补充12.11内容：最小生成树+DFS查询
给定一个包含 (n) 个顶点的无向正权连通图，顶点编号为 (1\sim n)。
首先求出该图的最小生成树，然后进行 (T) 次查询。每次给定两个顶点 (a,b)，要求输出最小生成树中从 (a) 到 (b) 的路径上，权值最大的边的权值。

**最小生成树（Kruskal）+树上路径查询**

Kruskal是从边的角度入手来求最小生成树（即最小支撑树）：所有边按照权值从小到大排序；初始化并查集；遍历每条边，如果两个端点不在一个集合中，就选择该边并合并集合；选出(n-1)条边后结束

**并查集**代码：判断两个顶点是否同属于一个集合
```
vector<int> fa;

void init(int n) {
    fa.resize(n + 1);
    for (int i = 1; i <= n; i++) {
        fa[i] = i;
    }
}

int find(int x) {
    if (fa[x] != x) {
        fa[x] = find(fa[x]);
    }
    return fa[x];
}
```

Kruskal中对并查集的使用：如果 fu == fv，说明两个顶点已经连通，再加入这条边会形成环，因此不能选择。
```
int fu = find(e.u);
int fv = find(e.v);

if (fu != fv) {
    fa[fu] = fv;
}
```

最小生成树的邻接表：原图使用边集（结构体数组）保存，Kruskal选出边后，将其加入新的邻接表，而且要双向添加到邻接表中，因为原图是无向图，最小生成树也是无向树

DFS查询路径最大边权：u,target分别为起点和终点，parent是u的父节点，maxW是这条路径上的最大权值；记录父节点是为了防止反复搜索（无向树）
```
int dfs(int u, int parent, int target, int maxW) {
    if (u == target) {
        return maxW;
    }

    for (auto e : tree[u]) {
        int v = e.first;
        int w = e.second;

        if (v == parent) {
            continue;
        }

        int result = dfs(v, u, target, max(maxW, w));

        if (result != -1) {
            return result;
        }
    }

    return -1;
}
```
































