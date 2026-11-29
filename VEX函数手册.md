# VEX 函数手册

> **先想清楚要处理什么，再确认输入、返回值与运行层级。** 这是一份随学习持续更新的工作手册，不要求死记参数。
>
> 学习范围：几何体函数、数组与基础数学 ｜ 最后整理：2026-11-29

[创建与删除](#创建与删除) · [拓扑查询](#拓扑查询) · [空间搜索](#空间搜索与射线) · [属性与数量](#属性与数量) · [数组](#数组) · [数学](#数学与插值) · [组合案例](#组合案例) · [追加模板](#追加模板)

---

## 阅读前：三个编号

| 写法 | 意义 |
| --- | --- |
| 输入 `0` / `1` / `2` | Wrangle 的第一 / 第二 / 第三个输入 |
| `@ptnum` / `@primnum` | 当前点 / 图元编号，取决于运行层级 |
| `@P` | 当前位置；示例默认在 Points 模式运行 |

**输入编号和点编号是两回事。** 其他输入中的点号不能直接当作第一输入的点号使用。以下示例中的读写几何体需处于可比较的同一坐标空间。

- **Points**：对每个点运行，适合逐点查询或修改。
- **Detail (only once)**：对整个几何体运行一次，适合创建整体结构或查询一个固定编号。
- `foreach`、`if`、`for` 是控制语句，不是函数；`@P`、`@ptnum` 是属性或绑定变量，也不是函数。

---

## 快速索引

| 想做什么 | 函数 | 返回或结果 |
| --- | --- | --- |
| 创建点 | [`addpoint`](#addpoint--创建点) | 新点编号 |
| 创建线或面 | [`addprim`](#addprim--创建图元) | 新图元编号 |
| 给图元依次接点 | [`addvertex`](#addvertex--给图元连接点) | 新顶点编号 |
| 删除图元 | [`removeprim`](#removeprim--删除图元) | 删除目标图元，可清理不再被引用的关联点 |
| 删除点 | [`removepoint`](#removepoint--删除点) | 删除点并影响依赖该点的图元 |
| 面找点 | [`primpoints`](#primpoints--图元找点) | 有序点号数组 |
| 点找面 | [`pointprims`](#pointprims--点找图元) | 图元编号数组 |
| 找边相连的点 | [`neighbours`](#neighbours--查找拓扑邻居) | 点编号数组 |
| 找最近已有点 | [`nearpoint`](#nearpoint--最近的点) | 点号；失败为 `-1` |
| 找范围内的点 | [`nearpoints`](#nearpoints--附近的点) | 点编号数组 |
| 找最近表面位置 | [`minpos`](#minpos--最近的位置) | 位置向量 |
| 沿方向射线求交 | [`intersect`](#intersect--射线求交) | 图元号；同时写出位置和 UVW |
| 读或写点属性 | [`point`](#point--读取点属性) / [`setpointattrib`](#setpointattrib--写入点属性) | 属性值 / 写入状态 |
| 查看点数 | [`npoints`](#npoints--点的数量) | 整数 |
| 数组加元素 | [`append`](#append--追加数组) | 原数组被修改 |
| 两点距离、混合、角度 | [`distance`](#distance--两点距离) / [`lerp`](#lerp--插值) / [`dot`](#dot--点积) 等 | 数值或向量 |

---

## 创建与删除

### `addpoint` · 创建点

**用途：** 在当前几何体添加点。**返回：** 新点编号。

```c
int pt = addpoint(0, {0, 1, 0});
```

新点号由函数返回，不一定等于其他输入里来源点的编号。传入位置时只指定位置；如果还需要颜色等属性，需另行处理。

[官方文档](https://www.sidefx.com/docs/houdini/vex/functions/addpoint.html)

### `addprim` · 创建图元

**用途：** 创建多边形、折线等。**返回：** 新图元编号。

```c
int line = addprim(0, "polyline", pt0, pt1);
int face = addprim(0, "poly", pt0, pt1, pt2);
```

`polyline` 是折线，`poly` 是多边形。点号属于当前几何体；点的连接顺序会影响多边形朝向。

[官方文档](https://www.sidefx.com/docs/houdini/vex/functions/addprim.html)

### `addvertex` · 给图元连接点

**用途：** 为当前几何体中的图元追加一个引用指定点的顶点。**返回：** 新顶点编号。

```c
int face = addprim(0, "poly");
addvertex(0, face, pt0);
addvertex(0, face, pt1);
addvertex(0, face, pt2);
```

顶点属于图元，并引用点；多个面可以共享一个点，但各面各有自己的顶点。追加顺序决定连接顺序。不要保留空多边形作为最终结果。

[官方文档](https://www.sidefx.com/docs/houdini/vex/functions/addvertex.html)

### `removeprim` · 删除图元

**用途：** 删除指定图元，按需清理不再被其他图元引用的关联点。

```c
removeprim(0, 0, 0); // 删除 0 号图元，保留点
removeprim(0, 0, 1); // 删除图元，并删除其不再被其他图元引用的关联点
```

最后的 `1` 不会删除仍被其他图元引用的共享点；删点后剩余编号可能变化。

[官方文档](https://www.sidefx.com/docs/houdini/vex/functions/removeprim.html)

### `removepoint` · 删除点

**用途：** 删除指定点；关联图元会受影响。

```c
removepoint(0, 0);
```

删除点可能使图元失效或改变拓扑。可选参数会影响退化图元的删除行为；具体情况观察结果并查文档。

[官方文档](https://www.sidefx.com/docs/houdini/vex/functions/removepoint.html)

---

## 拓扑查询

> 拓扑关系看的是**实际引用和边连接**，不是空间距离。

### `primpoints` · 图元找点

**输入：** 图元编号。**返回：** 该图元的点编号数组，按图元顶点顺序排列。

```c
int pts[] = primpoints(0, 0); // 第一输入，0 号图元
```

可以用 `foreach` 遍历数组；共享点可能同时出现在多个图元的结果里。

[官方文档](https://www.sidefx.com/docs/houdini/vex/functions/primpoints.html)

### `pointprims` · 点找图元

**输入：** 点编号。**返回：** 引用该点的图元编号数组。

```c
int prims[] = pointprims(0, 3); // 第一输入，3 号点
```

对照记忆：`primpoints` 是**面 → 点**；`pointprims` 是**点 → 面**。图元不只包括面，也包括曲线等。

[官方文档](https://www.sidefx.com/docs/houdini/vex/functions/pointprims.html)

### `neighbours` · 查找拓扑邻居

**用途：** 查找通过边与指定点直接连接的点。**返回：** 点编号数组。

```c
int pts[] = neighbours(0, chi("pt"));
```

返回数组没有特定顺序。两点即使在空间里很近，没有边连接也不算这里的邻居。

[官方文档](https://www.sidefx.com/docs/houdini/vex/functions/neighbours.html)

---

## 空间搜索与射线

### `nearpoint` · 最近的点

**用途：** 查找目标几何体中最近的已有点。**返回：** 点编号；未找到返回 `-1`。

```c
int pt = nearpoint(1, @P, chf("radius"));
if (pt >= 0) {
    vector target = point(1, "P", pt);
}
```

`0` 号点有效，判断成功应使用 `pt >= 0`。编号属于被搜索的输入，此处是第二输入。

[官方文档](https://www.sidefx.com/docs/houdini/vex/functions/nearpoint.html)

### `nearpoints` · 附近的点

**用途：** 查找距离指定位置在范围内的已有点。**返回：** 点编号数组。

```c
int pts[] = nearpoints(1, @P, chf("radius"));
```

结果按距离排序，编号属于被搜索的输入。若搜索当前几何体，当前点本身也可能包含在结果里；要不要排除取决于目的。

[官方文档](https://www.sidefx.com/docs/houdini/vex/functions/nearpoints.html)

### `minpos` · 最近的位置

**用途：** 查找目标几何体表面或曲线上最近的位置。**返回：** 位置向量。

```c
vector target = minpos(1, @P);
float dist = distance(@P, target);
```

返回的是位置，不是距离，也不是已有点编号。基本练习应保证目标输入含有效几何体。

[官方文档](https://www.sidefx.com/docs/houdini/vex/functions/minpos.html)

### `intersect` · 射线求交

**用途：** 从起点沿指定向量射向目标几何体。**返回：** 命中的图元编号；未命中返回 `-1`。交点位置和图元坐标通过变量写出。

```c
vector hitpos, uvw;
vector ray = {0, -10, 0};
int prim = intersect(1, @P, ray, hitpos, uvw);

if (prim >= 0) {
    @P = hitpos;
}
```

`ray` 的方向决定射线方向，长度决定搜索的最远距离。此例只移动命中的点，没命中的点保持原位；原有拓扑仍然存在。

[官方文档](https://www.sidefx.com/docs/houdini/vex/functions/intersect.html)

---

## 属性与数量

### `point` · 读取点属性

**用途：** 从指定输入和点号读取属性。**返回：** 对应的属性值。

```c
vector pos = point(1, "P", pt); // 读取第二输入的 pt 号点位置
```

先确认点号是否有效、来自哪个输入；`point` 不会自动找最近点。

[官方文档](https://www.sidefx.com/docs/houdini/vex/functions/point.html)

### `setpointattrib` · 写入点属性

**用途：** 写入当前几何体的指定点属性。**返回：** 写入状态。

```c
setpointattrib(0, "Cd", pt, {0, 1, 0}, "set");
```

最后的 `"set"` 表示直接设置。注意点号必须属于当前写入的几何体。

[官方文档](https://www.sidefx.com/docs/houdini/vex/functions/setpointattrib.html)

### `npoints` · 点的数量

**用途：** 读取输入几何体中的点数。**返回：** 整数。

```c
int count = npoints(1); // 第二输入的点数
```

常与 `for` 配合遍历：`i` 从 `0` 开始，条件写 `i < count`。

[官方文档](https://www.sidefx.com/docs/houdini/vex/functions/npoints.html)

### `chf` / `chi` · 读取节点参数

**用途：** 分别读取浮点参数和整数参数。

```c
float radius = chf("radius");
int pt = chi("pt");
```

在 Wrangle 中使用后，可通过 **Create Spare Parameters** 创建对应控件；参数名需匹配。

[文档：chf](https://www.sidefx.com/docs/houdini/vex/functions/chf.html) · [文档：chi](https://www.sidefx.com/docs/houdini/vex/functions/chi.html)

---

## 数组

### `append` · 追加数组

**用途：** 向数组末尾追加元素，也可以追加同类型数组中的全部元素。修改的是第一个数组。

```c
int a[] = {0, 1};
append(a, 2);       // a = {0, 1, 2}
int b[] = {3, 4};
append(a, b);       // a = {0, 1, 2, 3, 4}
```

`push` 也支持这两种追加方式。追加只操作数组，不会自动创建点；合并也不会自动去重。之前曾误说 VEX 使用 `extend()`，此处已纠正。

[文档：append](https://www.sidefx.com/docs/houdini/vex/functions/append.html) · [文档：push](https://www.sidefx.com/docs/houdini/vex/functions/push.html)

---

## 数学与插值

| 函数 | 作用 | 示例 / 注意 |
| --- | --- | --- |
| [`distance`](https://www.sidefx.com/docs/houdini/vex/functions/distance.html) | 两个位置之间的距离 | `distance(@P, target)` |
| [`lerp`](https://www.sidefx.com/docs/houdini/vex/functions/lerp.html) | 两个值之间按比例插值 | `lerp(a, b, amount)`；0 是 a，1 是 b |
| [`clamp`](https://www.sidefx.com/docs/houdini/vex/functions/clamp.html) | 把值限制在范围内 | `clamp(x, 0.0, 1.0)` |
| [`sin`](https://www.sidefx.com/docs/houdini/vex/functions/sin.html) / [`cos`](https://www.sidefx.com/docs/houdini/vex/functions/cos.html) | 由角度计算三角函数值 | 输入是弧度，常用于圆周坐标 |
| [`normalize`](https://www.sidefx.com/docs/houdini/vex/functions/normalize.html) | 单位化向量 | 方向判断前应确认向量非零 |
| [`dot`](https://www.sidefx.com/docs/houdini/vex/functions/dot.html) | 两向量点积 | 两个非零单位向量的点积等于夹角余弦 |
| [`acos`](https://www.sidefx.com/docs/houdini/vex/functions/acos.html) | 反余弦 | 输出弧度；输入应在 -1 到 1 范围 |
| [`degrees`](https://www.sidefx.com/docs/houdini/vex/functions/degrees.html) | 弧度转角度 | `degrees(radians_value)` |

**由两个非零方向向量求夹角：**

```c
float d = dot(normalize(a), normalize(b));
float angle = degrees(acos(clamp(d, -1.0, 1.0)));
```

结果为 `0°–180°` 的夹角，不包含顺逆时针方向。`clamp` 用于处理浮点误差。

---

## 组合案例

### 范围连线，并避免重复

**设置：** Point Wrangle；搜索和创建都针对第一输入的同一组点。

```c
int pts[] = nearpoints(0, @P, chf("radius"));

foreach (int pt; pts) {
    if (@ptnum < pt) {
        addprim(0, "polyline", @ptnum, pt);
    }
}
```

点号较小的一方负责创建连线，既避免同一对点重复连线，也排除自己连接自己。一个点仍可连接多个点；最终它也可以连着比自己编号小的点。

### 第二输入的点按顺序组成面

**设置：** Detail Wrangle；第二输入至少有三个按预期顺序排列的点，且两个输入在可比较的同一坐标空间。此示例只复制位置。

```c
int face = addprim(0, "poly");
int count = npoints(1);

for (int i = 0; i < count; i++) {
    vector pos = point(1, "P", i);
    int newpt = addpoint(0, pos);
    addvertex(0, face, newpt);
}
```

读取第二输入点的位置 → 在当前几何体创建新点 → 用**新点号**连接。点号顺序不符合轮廓顺序时，面可能自交；点顺序反转会改变面朝向。

---

## 追加模板

以后在对应分类下复制这个结构；分类变大时可拆出独立页面，再在顶部索引保留链接。

```markdown
### `函数名` · 一句话用途

**用途：** 做什么。**返回：** 类型和含义。

```c
// 输入、运行层级和必要条件
函数调用;
```

**注意：** 输入编号、失败值、边界情况，以及是否修改几何体。

[官方文档](官方链接)
```

> 模板中的代码块嵌套展示时，外层请使用四个反引号；实际新增条目只需保留内部代码块。

---

**学习记录：** [11 月 28 日几何体函数笔记](2026-11-28-vex.md) ｜ 课程：[日本小哥 VEX 课 P58](https://www.bilibili.com/video/BV1CNYeeVEx6?p=58)
