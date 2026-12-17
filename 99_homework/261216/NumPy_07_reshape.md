# NumPy 실습 07 | 배열 형태 변경과 전치

문제별로 셀을 나누어 코드를 작성하세요. 빈칸(____)이 있으면 채우고, 실행 결과가 제시된 문제는 출력값을 비교하세요. 모든 셀을 순서대로 실행한 뒤 결과가 저장된 노트북(.ipynb) 한 개를 제출하세요.

## 문제 1. 빈칸 채우기

원소 12개를 열 6개인 표와 행 3개인 표로 바꾸도록 빈칸을 채우세요. 각 빈칸에는 자동 계산 값을 씁니다.

```python
import numpy as np

arr = np.arange(12)
a = arr.reshape(____, 6)
b = arr.reshape(3, ____)
print(a.shape)
print(b)
```

**실행 결과**

```text
(2, 6)
[[ 0  1  2  3]
 [ 4  5  6  7]
 [ 8  9 10 11]]
```

## 문제 2. 실행 결과에 맞춰 코드 작성

1차원 배열 `v`의 앞에 길이 1인 축을 추가한 shape, 뒤에 추가한 shape, 뒤에 추가한 배열에서 그 축을 다시 제거한 shape를 차례로 출력해 아래 실행 결과가 나오게 하세요.

```python
import numpy as np

v = np.array([4, 5, 6])
```

**실행 결과**

```text
(1, 3)
(3, 1)
(3,)
```

## 문제 3. 빈칸 채우기

펼친 결과를 고쳤을 때 원본이 바뀌는 쪽과 바뀌지 않는 쪽이 실행 결과처럼 나오도록 빈칸을 채우세요.

```python
import numpy as np

arr = np.array([[1, 2], [3, 4]])
flat_view = np.____(arr)
flat_copy = arr.____()
flat_view[0] = 100
flat_copy[1] = 200
print(arr)
print(flat_copy)
```

**실행 결과**

```text
[[100   2]
 [  3   4]]
[  1 200   3   4]
```

## 문제 4. 실행 결과에 맞춰 코드 작성

3행 2열 배열 `X`의 전치와, 전치한 배열과 `X`의 행렬곱을 차례로 출력해 아래 실행 결과가 나오게 하세요.

```python
import numpy as np

X = np.arange(1, 7).reshape(3, 2)
```

**실행 결과**

```text
[[1 3 5]
 [2 4 6]]
[[35 44]
 [44 56]]
```

## 문제 5. 빈칸 채우기

같은 값 0~5를 열 우선 순서와 행 우선 순서로 배치하도록 빈칸을 채우세요.

```python
import numpy as np

values = np.arange(6)
print(values.reshape((2, 3), order=____))
print(values.reshape((3, 2), order=____))
```

**실행 결과**

```text
[[0 2 4]
 [1 3 5]]
[[0 1]
 [2 3]
 [4 5]]
```
