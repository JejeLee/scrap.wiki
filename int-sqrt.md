곱하기 연산을 최소화한 정수형 제곱근 구하기.
```
def sq2(x:int) -> float:
    m = 0x40000000
    r = 0
    nr = 0
    while True:
        nr = m | r
        r >>= 1
        if nr <= x:
            x -= nr
            r += m
        m >>= 2
        if m == 0:
            break
    return r
```
