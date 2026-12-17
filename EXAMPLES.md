# lovab-noscript-lint examples

Worked examples for lovab-noscript-lint: each one shows a small input with a noscript lint problem and the exact report it produces.

## Example 1

```
$ lovab-noscript-lint sample1.txt
lovab-noscript-lint: page 1: ok (noscript lint)
```

Exit status: 0.

## Example 2

```
$ lovab-noscript-lint sample2.txt
lovab-noscript-lint: page 2: warn (noscript lint)
```

Exit status: 1.

## Example 3

```
$ lovab-noscript-lint sample3.txt
lovab-noscript-lint: page 3: warn (noscript lint)
```

Exit status: 1.

