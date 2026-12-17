# NumPy 실습 | 정렬과 배열 병합 및 분할

문제별로 셀을 나누어 코드를 작성하세요. 빈칸(____)이 있으면 채우고, 실행 결과가 제시된 문제는 출력값을 비교하세요. 모든 셀을 순서대로 실행한 뒤 결과가 저장된 노트북(.ipynb) 한 개를 제출하세요.

## 05 | 정렬과 인덱스

### 문제 1. 빈칸 채우기

`arr`의 오름차순, 내림차순 정렬 결과와 오름차순으로 가져올 원본 위치를 출력하도록 빈칸을 채우세요.

```python
import numpy as np

arr = np.array([7, 2, 9, 4, 1])
print(np.sort(arr))
print(np.sort(arr)____)
print(np.____(arr))
```

**실행 결과**

```text
[1 2 4 7 9]
[9 7 4 2 1]
[4 1 3 0 2]
```

### 문제 2. 실행 결과에 맞춰 코드 작성

점수가 높은 순으로 이름과 점수를 함께 정렬해 아래 실행 결과가 나오게 하세요. 점수가 같으면 원래 순서를 유지합니다.

```python
import numpy as np

names = np.array(["민수", "지은", "현우", "서연"])
scores = np.array([72, 95, 88, 95])
```

**실행 결과**

```text
['지은' '서연' '현우' '민수']
[95 95 88 72]
```

### 문제 3. 빈칸 채우기

2행 3열 배열을 행 안에서, 열 안에서, 전체를 한 줄로 정렬하도록 빈칸을 채우세요.

```python
import numpy as np

arr = np.array([[9, 3, 5],
                [2, 8, 1]])
print(np.sort(arr, axis=____))
print(np.sort(arr, axis=____))
print(np.sort(arr, axis=____))
```

**실행 결과**

```text
[[3 5 9]
 [1 2 8]]
[[2 3 1]
 [9 8 5]]
[1 2 3 5 8 9]
```

### 문제 4. 실행 결과에 맞춰 코드 작성

각 행의 정렬 인덱스를 구하고, 그 인덱스로 각 행의 값을 정렬해 아래 실행 결과가 나오게 하세요. `np.sort`는 쓰지 않습니다.

```python
import numpy as np

arr = np.array([[30, 10, 20],
                [5, 15, 25]])
```

**실행 결과**

```text
[[1 2 0]
 [0 1 2]]
[[10 20 30]
 [ 5 15 25]]
```

### 문제 5. 빈칸 채우기

원본 배열을 직접 정렬하는 메서드의 반환값과 정렬 뒤의 원본을 출력하도록 빈칸을 채우세요.

```python
import numpy as np

arr = np.array([5, 3, 8])
result = arr.____()
print(result)
print(arr)
```

**실행 결과**

```text
None
[3 5 8]
```

### 문제 6. 정렬 인덱스로 값 가져오기

오름차순 정렬 인덱스를 구하고, 그 인덱스로 원본 배열에서 값을 가져와 출력하세요.

```python
import numpy as np

arr = np.array([15, 10, 20])
```

**실행 결과**

```text
[1 0 2]
[10 15 20]
```

## 06 | 배열 병합과 분할

### 문제 1. 빈칸 채우기

1번 열 앞에 0으로 채운 열을 넣은 배열과, 0번 행을 지운 배열을 출력하도록 빈칸을 채우세요.

```python
import numpy as np

arr = np.arange(1, 7).reshape(2, 3)
print(np.____(arr, 1, 0, axis=____))
print(np.____(arr, 0, axis=____))
print(arr)
```

**실행 결과**

```text
[[1 0 2 3]
 [4 0 5 6]]
[[4 5 6]]
[[1 2 3]
 [4 5 6]]
```

### 문제 2. 실행 결과에 맞춰 코드 작성

`a` 아래에 `b`를 행으로 이어 붙이고, 그 결과와 shape를 출력해 아래 실행 결과가 나오게 하세요.

```python
import numpy as np

a = np.array([[1, 2], [3, 4]])
b = np.array([[5, 6]])
```

**실행 결과**

```text
[[1 2]
 [3 4]
 [5 6]]
(3, 2)
```

### 문제 3. 빈칸 채우기

키와 몸무게 1차원 배열을 각각 한 열로 세워 3행 2열 표를 만들도록 빈칸을 채우세요.

```python
import numpy as np

heights = np.array([170, 165, 180])
weights = np.array([65, 55, 80])
table = np.____((heights, weights))
print(table)
print(table.shape)
```

**실행 결과**

```text
[[170  65]
 [165  55]
 [180  80]]
(3, 2)
```

### 문제 4. 실행 결과에 맞춰 코드 작성

4행 3열 배열 `arr`를 행 방향으로 두 조각으로 나누고, 조각을 하나씩 출력해 아래 실행 결과가 나오게 하세요.

```python
import numpy as np

arr = np.arange(1, 13).reshape(4, 3)
```

**실행 결과**

```text
[[1 2 3]
 [4 5 6]]
[[ 7  8  9]
 [10 11 12]]
```

### 문제 5. 빈칸 채우기

두 1차원 배열을 행으로 쌓은 표, 새 축 1로 쌓은 표를 만들고, 원소 7개를 세 조각으로 나눈 길이를 출력하도록 빈칸을 채우세요.

```python
import numpy as np

a = np.array([1, 2, 3])
b = np.array([4, 5, 6])
print(np.____((a, b)))
print(np.stack((a, b), axis=____))
pieces = np.____(np.arange(7), 3)
print([part.size for part in pieces])
```

**실행 결과**

```text
[[1 2 3]
 [4 5 6]]
[[1 4]
 [2 5]
 [3 6]]
[3, 2, 2]
```

### 문제 6. 1차원 배열 병합

np.concatenate와 np.hstack으로 두 배열을 각각 이어 붙이고 결과를 한 줄씩 출력하세요.

```python
import numpy as np

a = np.array([1, 2, 3])
b = np.array([4, 5, 6])
```

**실행 결과**

```text
[1 2 3 4 5 6]
[1 2 3 4 5 6]
```

### 문제 7. 2차원 배열 병합

a 아래에 b를 붙이세요. np.concatenate와 np.vstack을 각각 사용해 두 결과를 차례로 출력하세요.

```python
import numpy as np

a = np.array([[1, 2], [3, 4]])
b = np.array([[5, 6], [7, 8]])
```

**실행 결과**

```text
[[1 2]
 [3 4]
 [5 6]
 [7 8]]
[[1 2]
 [3 4]
 [5 6]
 [7 8]]
```
