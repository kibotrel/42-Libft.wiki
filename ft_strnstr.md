```C
char	*ft_strnstr(const char *haystack, const char *needle, size_t n)
```

**Description :**

Search the first occurrence of the string `needle` into the string `haystack` until `n` characters are checked in `haystack`.

**Return Value :**

The function returns the string `haystack` starting from the first character of the first occurrence of `needle`. If string `needle` is empty, the whole string `haystack` is returned. Finally if `needle` is nowhere in `haystack`, `NULL` is returned.

[**Source code**](https://github.com/kibotrel/42-Libft/blob/master/srcs/control/ft_strnstr.c)
