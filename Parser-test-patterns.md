```
[outer snippet code]
return $value;
```

```
[inner snippet code]
return date('h-i-s');
```

```
[[outer?value=[[inner]] ]]
```

output value is fixed

```
[!outer?value=[[inner]] !]
```
output value is fixed
```
[[outer?value=[!inner!] ]]
```
output value is fixed
```
[!outer?value=[!inner!] !]
```
output value is dynamic
