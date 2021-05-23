
***

## **검색 알고리즘은 데이터 집합에서 원하는 값을 가진 원소를 찾아내는 알고리즘이다.**

***

# 검색과 키

## Key(키)
검색 알고리즘에서 검색 조건에 따라 어떠한 항목에 주목하는데, 이렇게 주목하는 항목을 키(Key)라고 한다.
검색에서는 조건을 하나만 지정할 수도 있고 논리곱(&&)이나 논리합(||)을 사용하여 복합해서 지정할 수도 있다.

## Search(검색)
검색 알고리즘에는 다양한 방법이 있지만 그 중 배열 검색, 연결 리스트 검색, 이진 검색 트리 검색 등 자료구조에 의존하는 알고리즘이 있다.

이번 페이지에서는 배열 검색 알고리즘중 선형검색, 이진 검색, 해시법에 대해 다룰 것이다.

***

# Liniear search(선형 검색)
**선형검색이란  무작위로 늘어놓은 데이터 셋에서 원하는 키값을 가진 원소를 찾기 위해 앞에서부터 차례대로 스캔하는 방법이다.**

## 선형검색(Linear search a.k.a Sequential search) 동작 방식
일반적으로 가장 떠올리기 쉬운 알고리즘이며 구현하기도 제일 쉬운 알고리즘이다.
예를들어 배열의 원소가 2, 4, 5, 7, 1, 9, 3, 8, 6 이고, 9를 찾으려고 할 때 선형 검색은 아래와 같이 동작한다.

1. 0번 인덱스와 찾고자하는 키값과 비교한다.
2. 이때 키 값은 9이고 0번 인덱스는 2이므로 다음 인덱스로 넘어간다.
3. 다음 1번 인덱스는 4 이므로 다음 인덱스로 넘어간다.
4. 위의 과정을 반복한다.
5. 5번 인덱스와 키가 일치하므로 인덱스 번호인 5를 반환한다.

이렇게 선형검색은 앞에서부터 차례대로 검색하기 때문에 순차검색(Sequential Search)이라고 부르기도한다.

앞에서부터 차례대로 검색하기 때문에 시간복잡도는 O(n) 이다.

### 코드
선형검색 알고리즘을 Python과 C++로 구현하면 아래와 같다.

```python
#Python code

from typing import Sequence

def LinearSearch(arr: Sequence, key: int):
    for i in range(len(arr)):
        if arr[i] == key:
            return i

    return False


if __name__ == '__main__':
    arr = [2, 4, 5, 7, 1, 9, 3, 8, 6]

    result = LinearSearch(arr, 9)
    if result is not False:
        print("9는", result, "번 index에 있습니다.")

    elif result is False:
        print("Key를 찾을 수 없습니다.")
```

```c++
//C++ code

#include <iostream>
using namespace std;

int LinearSearch(int* arr, int index, int key){
    for(int i = 0; i < index; i++){
        if(arr[i] == key) return i;
    }
    return -1;
}

int main(int argc, const char * argv[]) {
    int arr[9] = {2, 4, 5, 7, 1, 9, 3, 8, 6};
    int result = LinearSearch(arr, 9, 9);
    if(result == -1) cout << "Key를 찾을 수 없습니다." << endl;
    else cout << "9는 " << result << "번 index에 있습니다." << endl;
    return 0;
}
```
***

# Binary Search(이진검색)

**이진검색인 이미 정렬된 배열에서 효율적으로 키를 찾을 수 있는 검색 알고리즘이다.**

## 이진검색(Binary Search) 동작방식

이진검색은 **이미 정렬이 되어있다는 점**을 이용하여 키를 효율적으로 찾아낼 수 있다.

먼저 중앙값을 찾고 중앙값과 키를 비교하여 만약 키가 더 크다면 중앙값보다 큰 값들의 중앙값을 찾아서 키를 찾을 때까지 반복한다.

만약 1, 2, 4, 6, 7, 8, 9, 11, 12, 15, 17, 18, 20, 22, 23, 31, 33 이라는 원소를 가진 배열에서 31이라는 값을 찾으려고 한다면 아래처럼 동작한다.

1. 중앙값 12와 키를 비교했을 때 키가 더 크므로 범위를 9index부터 16index로 좁힌다.
2. 검색범위의 중앙값인 20과 키를 비교했을 때 키가 더 크므로 범위를 13index부터 16index로 좁힌다.
3. 위의 과정을 반복한다.
4. 중앙값과 키가 같아지면(15index) 인덱스 번호를 반환한다.







