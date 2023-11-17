# 题目描述
该题目是计算雇佣K个工人的最小成本。
给定一个只含正整数的数组costs, costs[i]表示雇佣第i个工人的成本。
给定一个正整数k，表示雇佣的工人人数
给定一个正整数candidates，表示每轮选取工人时，候选人的数量。
以下是规则：
1. 每一次只能挑一位成本最小的工人，直到挑到k个，costs长度一定大于等于k
2. 每一次有两个候选池，初始的时候，候选池A是从costs的0位置开始，长度为candidates。候选池B是从costs的最后一个元素开始，长度最大为candidates。注意这两个候选池的人不能重复。
3. 从候选池A，B中挑选出成本最小的那个人，计入总成本，并将该人从候选池移除。如果A，B中存在同样成本的工人，则挑选索引更靠前的人。
4. 当某个人从候选池被移除后，且costs里还有没有加入候选池的情况下，若是从A中被移除则把上一次A最后一个人索引+1加入候选池A，同理B。
5. 返回总成本最小的总和

小声吐槽：英文版的题目描述根本读不懂，下面的评论全是骂出题人的英文的，非常有趣
<img width="632" alt="截屏2023-11-17 下午3 23 41" src="https://github.com/ShellyDeng08/My_Website/assets/149735476/0cb34f17-040d-4352-9a08-ee04ff7de67f">

# 思路
这个题目最优的解法是构建最小堆，关于最小堆是什么以及如何构建最小堆可以参考：https://www.geeksforgeeks.org/introduction-to-min-heap-data-structure/
## Golang版最小堆
golang可以用包"container/heap"：
```
import (
    "container/heap"
)

type IntHeap []int

func (h IntHeap) Less(i, j int) bool {
    return h[i] < h[j]
}

func (h IntHeap) Swap(i, j int) {
    h[i], h[j] = h[j], h[i]
}

func (h IntHeap) Len() int{
    return len(h)
}

func (h *IntHeap) Push(v any) {
    *h = append(*h, v.(int))
}

func (h *IntHeap) Pop() any {
	old := *h
	n := len(old)
	x := old[n-1]
	*h = old[0 : n-1]
	return x
}
```
## JavaScript版最小堆
```
// 用数组构建最小堆，堆顶元素是最小值
// 最小堆是一种特殊的完全二叉树，满足根节点坐标为n，其左节点坐标为2n+1(如果有)，🈶️节点坐标为2n+2(如果有)
class MinHeap {
    data: Array<number>;
    size: number
    constructor() {
        this.data = []
        this.size = 0
    }

    // 将元素加入最小堆时，先把元素加入堆的末尾，然后再向上移动该元素，移动的条件是该元素大于其父元素，则与父元素交换
    push(value: number) {
        this.data[this.size] = value
        this.size++
        this._up()
    }

    _up() {
        let index = this.size-1
        while(index > 0) {
            // 找父节点的索引，这里的公式也要注意，容易写错
            const parentIdx = Math.floor((index-1) / 2) 
            // 判断是否要与父节点交换位置
            if (this.data[parentIdx] > this.data[index]) {
                this._swap(this.data, parentIdx, index)
                index = parentIdx
            } else {
                break
            }
            
        }
    }

    
    // 将堆顶元素删除时，先将堆顶元素取出来，再把堆末尾的元素放在堆顶，再对该元素执行向下移动操作
    // 移动条件满足目标元素比两个任意子节点大，则与子节点交换位置
    // 这里不使用删除数组空间的操作，而是使用delete将元素删除，保留其在数组的位置，这样删除性能更好，不需要动用内存复制
    pop(): number | undefined {
        if (this.size <= 0) return;
        const top = this.data[0]
        // 把堆末尾的元素放到堆顶
        this.data[0] = this.data[this.size-1]
        // 删除堆末尾的元素
        delete this.data[this.size-1]
        // 更新堆的长度
        this.size--
        this._down()
        return top
    }

    _down() {
        
        let i = 0
        while (i*2 + 1 < this.size) {
            // 取左子节点的索引
            let j = i*2 + 1
            // 找左右子节点更小的那个数的索引
            if (j+1 < this.size && this.data[j] > this.data[j+1]) {
                j++
            }
            // 判断是否要与子节点交换位置
            if (this.data[i] > this.data[j]) {
                this._swap(this.data, i, j)
                // 容易出错，不能在循环里面把j的值设置好再把j赋值给下一次的i,
                // 因为在这里面，j的值可能发生变化，也就是如果右节点更小，那么就会用右和父交换
                // 下一次循环时，应该以右为新的父
                i=j
            } else {
                break
            }

        }
    }
    _swap(arr: Array<number>, i: number, j: number) {
        const temp = arr[i]
        arr[i] = arr[j]
        arr[j]=temp
    }

    peek(): number | undefined {
        if (this.size <= 0) return;
        return this.data[0]
    }
}
```
# 解法1
使用两个最小堆，分别保存从数组头的candidates个和从数组尾的Max(candidates)个元素
```
    set1, set2 := &IntHeap{}, &IntHeap{}
    heap.Init(set1)
    heap.Init(set2)
    i, j := 0, len(costs) - 1
    for i < candidates {
        heap.Push(set1, costs[i])
        i++
    }
//&& j >= i是为了防止与set1的元素重合
    for lens - j <= candidates && j >= i {
        heap.Push(set2, costs[j])
        j--
    }
```
满足k>0时，比较两个堆顶的元素，如果set2的堆顶元素不大于set1的堆顶元素，从set1的堆顶pop出来，加入总的sum，同时如果此时i <= j, 说明还有剩余的元素可以加入set1。否则只推出元素即可。
## 代码
```
func totalCost(costs []int, k int, candidates int) int64 {
    var (
        set1 = &IntHeap{}
        set2 = &IntHeap{}
        sum int
        i = 0
        j = len(costs) - 1
    )
    for i < candidates {
        heap.Push(set1, costs[i])
        i++
    }
    for len(costs) - j <= candidates && j >= i {
        heap.Push(set2, costs[j])
        j--
    }

    

    for k > 0 && (set1.Len() > 0 || set2.Len() > 0) {
        if set1.Len() <= 0 {
            sum += heap.Pop(set2).(int)
            
        } else if set2.Len() <= 0 {
            sum += heap.Pop(set1).(int)
        } else {
            if set1.Peek().(int) <= set2.Peek().(int) {
                sum+= heap.Pop(set1).(int)
                if i <= j {
                    heap.Push(set1, costs[i])
                    i++
                }
            } else {
                sum += heap.Pop(set2).(int)
                if j >= i {
                    heap.Push(set2, costs[j])
                    j--
                }
            }
        }
        
        k--
    }
    return int64(sum)
}

func intMin(a, b int) int {
    if a < b {
        return a
    }
    return b
}
```
## 时间复杂度和空间复杂度
Time complexity: O(KC*logC)

Space complexity: O(C)

<img width="626" alt="截屏2023-11-17 下午3 58 20" src="https://github.com/ShellyDeng08/My_Website/assets/149735476/1ffd2df3-851f-4df1-b4b4-b2fdd184739f">

来都来了，点个star再走吧～https://github.com/ShellyDeng08/My_Website
