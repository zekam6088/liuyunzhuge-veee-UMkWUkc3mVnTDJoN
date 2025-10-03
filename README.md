dp 总结 1

闲来无事, 把刚学明白的 dp 笔记整理一下.

shout out to professor [Adzlpxsn](https://github.com).

# 基本的, 状态, 转移, 方程

## 状态

一句话概况即为当前的属性.

比如说, 贝贝现在是 303030 岁, 发了 000 张专辑, 我们就可以说 f30=0f\_{30}=0f30​=0.

这里我们说 303030 和 000 是不同的信息, 所以一个状态 fx=yf\_{x}=yfx​=y 里包含的信息其实有 xxx 和 yyy.

同样的, fx,y=zf\_{x,y}=zfx,y​=z 里包含的信息有 333 个, 即 xxx yyy zzz.

## 转移

转移, 就是说用 fxf\_{x}fx​ 推算 fyf\_{y}fy​, 或者用 fxf\_{x}fx​ 和 fyf\_{y}fy​ 推算 fzf\_{z}fz​.

举个例子.

贝贝的新专辑 "金手指", 第 xxx 首歌是 boombap 还是 trap 取决于第 x−1x-1x−1 首和第 x−2x-2x−2 首, 即 fx=(fx−1+fx−2) mod 2f\_{x}=(f\_{x-1}+f\_{x-2}) \bmod 2fx​=(fx−1​+fx−2​)mod2. 那么我们就说 fxf\_{x}fx​ 由 fx−1f\_{x-1}fx−1​ 和 fx−2f\_{x-2}fx−2​ 转移而来.

## 方程

方程就是把转移的过程写成人类能看懂的东西, 比如 "数学语言" "自然语言" "编程语言".

# 线性 dp

最简单的线性 dp, 就是跳跃问题.

[problem:AtCoder-dp\_a](https://github.com)

考虑状态, 我们让 fxf\_{x}fx​ 表示现在位于 stonexstone\_{x}stonex​ 时最少跳了多少.

转移就比较容易了, fx=std::min⁡(fx−2+∣hx−2−hx∣,fx−1+∣hx−1−hx∣)f\_{x}=\operatorname{std::min}(f\_{x-2}+|h\_{x-2}-h\_{x}|,f\_{x-1}+|h\_{x-1}-h\_{x}|)fx​=std::min(fx−2​+∣hx−2​−hx​∣,fx−1​+∣hx−1​−hx​∣).

没什么好讲的, 注意边界条件初始化就好了, 难的题就很难.

# 背包 dp

这个就好玩了.

## 01 背包

我个人觉得背包 dp 和线性 dp 大抵是有血缘关系的罢.

[problem:AtCoder-dp\_d](https://github.com)

可以想到, 我们让 fcf\_{c}fc​ 表示在背包容量为 ccc 时的最大价值.

于是有转移方程 fc=std::max⁡(fc,fc−wx+vx)f\_{c}=\operatorname{std::max}(f\_{c},f\_{c-w\_{x}}+v\_{x})fc​=std::max(fc​,fc−wx​​+vx​).

那么这时候我们有一个问题.

> 如果内层循环从 wxw\_{x}wx​ 枚举到 WWW, 那么有可能会造成重复选择, 但题意说每个物品只有 111 个.

于是我们可以调转内层循环的方向, 从 WWW 枚举到 wxw\_{x}wx​, 此时每个物品就只会被选一次了.

代码

```
|  |  |
| --- | --- |
|  | for(ll	x=1;x<=n;x++)	// 枚举每个物品 |
|  | for(ll	c=W;w[x]<=c;c--)	// 枚举背包大小 |
|  | f[c]=std::max(f[c],f[c-w[x]]+v[x]);	// 转移 |
|  | std::cout<"\n"; |
```

## 完全背包

再考虑, 如果每个物品可以选无数次呢?

[problem:洛谷-P1616](https://github.com):[nuts坚果](https://jianyong.org)

显然, 只要把内层循环的方向调回去就可以了.

```
|  |  |
| --- | --- |
|  | for(ll	x=1;x<=n;x++)	// 枚举每个物品 |
|  | for(ll	c=w[x];c<=W;c++)	// 枚举背包大小 |
|  | f[c]=std::max(f[c],f[c-w[x]]+v[x]);	// 转移 |
|  | std::cout<"\n"; |
```

## 多重背包

现在我们说, 每个物品不止有 111 个, 但也不能无限选, 于是我们说物品 xxx 有 txt\_{x}tx​ 个, 这就是多重背包.

[problem:洛谷-1776](https://github.com)

如果当成 txt\_{x}tx​ 个相同物品那么显然会超时, 因为 ∑x∈[1,n]tx≥+∞\sum\limits\_{x\in[1,n]}t\_{x}\ge+\infinx∈[1,n]∑​tx​≥+∞.

于是我们想, 我们学计算机最重要的是什么? 是二进制.

是的, 我们只要拆分成二进制就好了.

```
|  |  |  |
| --- | --- | --- |
|  | std::vector v,w; | |
|  | for(td	x=1;x<=n;x++){ |
|  | td	vx,wx,tx; |
|  | std::cin>>vx>>wx>>tx; |
|  | for(td	f=1;f<=tx;f<<=1){	// 二进制分解 |
|  | v.emplace_back(vx*f); |
|  | w.emplace_back(wx*f); |
|  | tx-=f; |
|  | }	if(tx!=0){	// 最后还剩一点点, 单独做成一个 |
|  | v.emplace_back(vx*tx); |
|  | w.emplace_back(wx*tx); |
|  | } |
|  | } |
```

然后跑一遍 01 背包就解决了.

## 分组背包

当每一组物品里只能选 111 个的时候应该怎么办呢?

[problem:洛谷-P1757](https://github.com)

这里留给读者思考, 简单放一下代码, 和 01 背包也差不多.

```
|  |  |
| --- | --- |
|  | ll	t=0; |
|  | std::vector>g(n+1); |
|  | for(ll	x=1;x<=n;x++){ |
|  | ll	s; |
|  | std::cin>>w[x]>>v[x]>>s; |
|  | t=std::max(t,s); |
|  | g[s].emplace_back(x); |
|  | } |
|  | for(ll	s=1;s<=t;s++) |
|  | for(ll	c=W;0<=c;c--) |
|  | for(ll	x:g[s]) |
|  | if(w[x]<=c) |
|  | f[c]=std::max(f[c],f[c-w[x]]+v[x]); |
|  | std::cout<"\n"; |
```

# 时间复杂度总结

像线性 dp 就是 O(n∗k)O(n\*k)O(n∗k), 其中 kkk 为转移复杂度, 比如之后会讲的优化就能搞出 k=log⁡nk=\log nk=logn.

背包 dp 就比较固定了, 都是 O(n∗W)O(n\*W)O(n∗W). 特别的, 由于多重背包是二进制搞来的, 所以多重背包的 n′=∑x∈[1,n]log⁡xn'=\sum\limits\_{x\in[1,n]}\log xn′=x∈[1,n]∑​logx

# 下期预告

区间 dp, 状压 dp.
