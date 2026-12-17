# NumPy 실습 08 | 성능과 메모리

문제별로 셀을 나누어 코드를 작성하세요. 빈칸(____)이 있으면 채우고, 실행 결과가 제시된 문제는 출력값을 비교하세요. 모든 셀을 순서대로 실행한 뒤 결과가 저장된 노트북(.ipynb) 한 개를 제출하세요.

## 문제 1. 빈칸 채우기

원소 1000개 배열의 dtype과 데이터 크기(바이트)가 실행 결과처럼 나오도록 빈칸을 채우세요.

```python
import numpy as np

a = np.zeros(1000, dtype=____)
b = np.zeros(1000, dtype=____)
print(a.dtype, a.____)
print(b.dtype, b.nbytes)
```

**실행 결과**

```text
int64 8000
float32 4000
```

## 문제 2. 실행 결과에 맞춰 코드 작성

1~5의 제곱을 for 반복문과 `append`로 만든 리스트, 배열 연산으로 만든 배열을 출력하고, 두 결과가 같은지 확인해 아래 실행 결과가 나오게 하세요.

```python
import numpy as np

nums = list(range(1, 6))
```

**실행 결과**

```text
[1, 4, 9, 16, 25]
[ 1  4  9 16 25]
True
```

## 문제 3. 빈칸 채우기

0부터 1,000,000까지의 합을 구하는 데 걸린 시간을 재도록 빈칸을 채우세요. 걸린 시간은 PC마다 다르므로 0 이상인지만 출력합니다.

```python
import time
import numpy as np

arr = np.arange(1_000_001)
start = time.____()
total = np.____(arr)
elapsed = time.perf_counter() ____ start
print(total)
print(elapsed >= 0)
```

**실행 결과**

```text
500000500000
True
```

## 문제 4. 실행 결과에 맞춰 코드 작성

`arr`의 데이터 크기, `int32`로 바꾼 배열의 데이터 크기, 두 배열의 값이 같은지를 차례로 출력해 아래 실행 결과가 나오게 하세요.

```python
import numpy as np

arr = np.arange(1_000_000, dtype="int64")
```

**실행 결과**

```text
8000000
4000000
True
```

## 문제 5. 빈칸 채우기

임시 폴더의 파일을 `float32` 배열 5칸으로 매핑해 값을 쓴 뒤 변경 내용을 파일에 반영하는 메서드를 호출하고, 읽기 전용으로 다시 열어 출력하도록 빈칸을 채우세요.

```python
from pathlib import Path
from tempfile import TemporaryDirectory
import numpy as np

with TemporaryDirectory() as folder:
    file_path = Path(folder) / "data.dat"
    arr = np.memmap(file_path, dtype="float32", mode=____, shape=(5,))
    arr[:] = np.arange(5)
    arr.____()
    reader = np.memmap(file_path, dtype="float32", mode=____, shape=(5,))
    print(reader)
    print(reader.nbytes)
    del reader, arr
```

**실행 결과**

```text
[0. 1. 2. 3. 4.]
20
```
