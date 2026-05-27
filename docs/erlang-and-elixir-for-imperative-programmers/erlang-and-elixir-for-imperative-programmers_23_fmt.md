# 二进制与列表

b1 是一个包含三个整数的列表，分别用 8 位、8 位和 3 位编码。
```erlang
b1 = <<16,2,1::3>> # -> <<16,2,1::3>>
```
`binlist` 是一个包含三个整数的列表，分别用 8 位编码。
```erlang
binlist = <<16,2,1>> # -> <<16,2,1>>
to_char_list(binlist) # -> [16,2,1]
```

## 运算符

### Erlang - 运算符

```erlang
V1 = 1.0.
V2 = 3.
V3 = 2.
L1 = [1].
L2 = [2,3].
L3 = [2].
V1 == V2. % -> false
V1 + V2. % -> 4.0
V2 rem V3. % -> 1
L1 ++ L2. % -> [1,2,3]
L2 -- L3. % -> [3]
```

### Elixir - 运算符

```elixir
v1 = 1.0
v2 = 3
v3 = 2
l1 = [1]
l2 = [2,3]
l3 = [2]
v1 == v2 # -> false
v1 + v2 # -> 4.0
rem(v2,v3) # -> 1
l1 ++ l2 # -> [1,2,3]
l2 -- l3 # -> [3]
```

## 条件判断

### Erlang - 条件判断

```erlang
Flag = false.
case Flag of
    true -> 42;
    _ -> 0
end.
if
    Flag =:= true ->
        42;
    true ->
        0
end.
```

### Elixir - 条件判断

```elixir
flag = false
case flag do
    true -> 42
    _ -> 0
end
if flag == true do
    42
else
    0
end
```

## 模式匹配

### Erlang - 模式匹配

```erlang
P = {ok,{note,""}}.
{ok,_} = P. % -> {ok,{note,[]}}
{Ret,_} = P. % -> {ok,{note,[]}}
Ret. % -> ok
[] = P. % -> exception error: no match of right hand side value {ok,{note,[]}}
```

### Elixir - 模式匹配

```elixir
p = {:ok,{:note,""}}
{:ok,_} = p # -> {:ok, {:note, ""}}
{ret,_} = p # ->{:ok, {:note, ""}}
ret # -> :ok
[] = p # -> (MatchError) no match of right hand side value: {:ok, {:note, ""}}
```

## 守卫

### Erlang - 守卫

```erlang
% if 和 case 中的守卫见“条件判断”一节
return_boolean(N) when N =:= 42 -> true;
return_boolean(N) -> false.
FunReturnBoolean =
    fun
        (N) when N =:= 42 -> true;
        (N) -> false
    end.
```

### Elixir - 守卫

```elixir
# if 和 case 中的守卫见“条件判断”一节
def return_boolean(n) when n == 42 do
    true
end
def return_boolean(_n) do
    false
end
def fun_return_boolean() do
    fn
        n when n == 42 -> true
        n -> false
    end
end
```

## 函数

### Erlang - 函数

```erlang
F = fun (X,Y) -> X+Y end.
F(1,2). % -> 3
```

### Elixir - 函数

```elixir
f = fn (x,y) -> x+y end
f.(1,2) # -> 3
```

## 数据：列表、记录、映射和结构体

### Erlang - 列表

```erlang
L = [1,2,3].
hd(L). % -> 1
tl(L). % -> [2,3]
length(L). % -> 3
T = {hd(L),tl(L),"hello world"}. % -> {1,[2,3],"hello world"}
tuple_size(T). % -> 3
element(2,T). % -> [2,3]
setelement(2,T,[0]). % -> {1,[0],"hello world"}
T. % T 未改变 -> {1,[2,3],"hello world"}
```

### Elixir - 列表

```elixir
l = [1,2,3]
hd(l) # -> 1
tl(l) # -> [2,3]
length(l) # -> 3
t = {hd(l),tl(l),"hello world"} # -> {1, [2, 3], "hello world"}
tuple_size(t) # -> 3
elem(t,1) # -> [2,3]
put_elem(t,1,[0]) # -> {1, [0], "hello world"}
t # t 未改变 -> {1, [2, 3], "hello world"}
```

### Erlang - 记录

```erlang
- record (documentrecord, {docid, name}).
R = #documentrecord{docid=123, name="name"}.
% -> #documentrecord{docid = 123,name = "name"}
R#documentrecord.name. % -> "name"
F = fun (#documentrecord{docid=DocId} = D) ->
    D#documentrecord{docid=DocId+1} end .
F(R). % -> #documentrecord{docid = 124,name = "name"}
R. % R 未改变 -> #documentrecord{docid = 123,name = "name"}
```

### Elixir - 记录

```elixir
require Record
Record.defrecord :documentrecord, docid: 0, name: ""
@type documentrecord :: record(:documentrecord, docid: integer, name: String.t)
r = documentrecord(docid: 123,name: "name")
# -> {:documentrecord, 123, "name"}
documentrecord(r,:name) # -> "name"
f = fn (d) ->
    documentrecord(docid: documentrecord(d,:docid)+1,name: documentrecord(d,:name))
end
f.(r) # -> {:documentrecord, 124, "name"}
r # r 未改变 -> {:documentrecord, 123, "name"}
```

### Erlang - 映射

```erlang
M = #{{tomatosauce,spoon} => 3,
      {mozzarella,slices} => 8,
      {ham,slices} => 6}.
#{{ham,slices} := I} = M % 获取值
% -> #{{ham,slices} => 6,{mozzarella,slices} => 8,{tomatosauce,spoon} => 3}
I. % -> 6
M#{{mozzarella,slices} => 6}. % 更新
% -> #{{ham,slices} => 6,{mozzarella,slices} => 6,{tomatosauce,spoon} => 3}
M#{{mozzarella,slices} := 5, {pepperoni,piece} => 3}. % 更新并添加
% -> #{{ham,slices} => 6,
%      {mozzarella,slices} => 5,
%      {pepperoni,piece} => 3,
%      {tomatosauce,spoon} => 3}
```

### Elixir - 映射

```elixir
m = %{{:tomatosauce,:spoon} => 3,
      {:mozzarella,:slices} => 8,
      {:ham,:slices} => 6}
Map.get(m, {:ham,:slices}) # 获取值 -> 6
%{m | {:mozzarella,:slices} => 6} # 更新
```