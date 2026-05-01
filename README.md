# power-of-two
n = int(input())
if n == 1:
    print(True)
else:
    i = 0
    while 2**i <= n:
        if n == 2**i:
            print(True)
            break
        i += 1
    else:
        print(False)
