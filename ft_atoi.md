```C
    int     ft_atoi(char *str)
```

**Description :**

Function that takes a string in parameter and convert it to an integer. It first skips set characters considered "blank" and stop at the first sign `+` or `-` and then convert the following portion until it reaches either a non numeric character or the string's end.

**Return Value :**

Starting from the first sign `+`, `-` or the first numeric character it calculates the string's integer equivalent. If two signs happen at the beginning of the string, `0` is returned. Moreover, after the conversion if the number is less than **long long min** `0` is always returned and `-1` over **long long max**

[**Source code**](https://github.com/kibotrel/42-Libft/blob/master/srcs/ft_atoi.c)
