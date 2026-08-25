The goal here is to extract a float from a string, respecting types.


```python
targetString = '-97.51'
```


```python
def ExtractFloat(inputstr): #say len(inputstr) = n
    characteristic = '' ## integer part
    mantissa = '' ## fractional part
    neg = 1
    
    if '.' in inputstr: #O(n)
        left,dot,right = inputstr.partition('.') #~O(n) best case
        if '-' in left:
            junk,sign,digits = left.partition('-') #~O(m) best case for m = n/2
            if digits.isnumeric():
                neg = -1
        for c in left: #~O(m)
            if c.isnumeric():
                characteristic += c
        for c in right:
            if c.isnumeric(): #~O(m)
                mantissa += c
        characteristic = int(characteristic)
        mantissa = int(mantissa)/(10**len(mantissa))
        return (characteristic + mantissa)*(neg)
    else:
        return None #improve upon this
out = ExtractFloat(targetString) #~O(n) best case
print(out,type(out))
```

    -97.51 <class 'float'>
    

A little clunky; we have `for` iterations containing `if` checks all nested inside of an `if...else` block, and a possibly pesky `return None` for the `else` result. Room to improve! This [StackOverflow post](https://stackoverflow.com/questions/4703390/how-to-extract-a-floating-number-from-a-string) purports a regular expression solution, via the `re` library, to the above stated problem:


```python
import re
print(re.findall(r"[-+]?(?:\d*\.*\d+)", "Current Level: -13.2db or 14.2 or 3"))
testOutsRegex = re.findall(r"[-+]?(?:\d*\.*\d+)",targetString)
print(testOutsRegex[0], type(testOutsRegex[0]))
print(ExtractFloat(testOutsRegex[0]), type(ExtractFloat(testOutsRegex[0])))
```

    ['-13.2', '14.2', '3']
    -97.51 <class 'str'>
    -97.51 <class 'float'>
    

...but, we still have a string after execution, NOT a float. Further, what the heck does that code *do*? Insofaras actually producing a float, this */would/* present a primed "best case" for the function implemented earlier that */does/* produce a float...
- overall, the name of the game with regex is pattern matching; finding strings that fit a certain shape.
- the portion `\d*\.*\d+` looks for `(digits)(period)(digits)`:
    - `d` indicates digits being the "pattern" of focus,
    - the `+` looks for one or more occurrences of the desired pattern, i.e. one or more `char` that `isnumeric()` like above,
    - the `*` looks for 0 or more occurnces of the desired pattern,
    - `\.` uses the escape character `\` to match the exact character `'.'`;
        - ...SO, this allows for a mantissa necessarily following a period, with or without a leading characteristic.
- `[-+]?` searches for signs where `?` appears in sequence; in reference to above, it looks for a sign preceding the characteristic (if present) or decimal (if not).
- `r"..."` is a "raw" string, which passes through backslashes without change (i.e. escape characters).
- according to Google for Education (https://developers.google.com/edu/python/regular-expressions), the "usual" format is:
    ```match = re.search(pat, str)```
- `findall` behaves like a "loop through, repeat" of `search`.

Let's revise the function with regex:


```python
def ExtractFloatRe(inputstr): #say len(inputstr) = n
    try:
        extractedstr = re.search(r"[-+]?(?:\d*\.*\d+)",inputstr)
        if extractedstr == '':
            print('no float found')
            return None
    except ImportError:
        print('need regular expression package; is \'import re\' somewhere in the code?')
        return None
    
    neg = 1
    left,dot,right = inputstr.partition('.') #~O(n) best case
    
    if '-' in left:
        neg = -1
        left = left.replace('-','') #force unsigned so addition below works
    
    if left == '': #no leading digits
        characteristic = 0
        mantissa = int(right)
    elif right =='': #integer
        return neg*int(left)
    else: # x.y case, neither x nor y are zero
        characteristic = int(left)
        mantissa = int(right)

    return (characteristic + mantissa/(10**len(right)))*(neg)
    
out = ExtractFloatRe(targetString) #~O(n) best case
print(out,type(out))
```

    -97.51 <class 'float'>
    

It resolved a lot of the if/else structuring to no longer need nesting and iterations down to simply seeing whether or not there are digits on either side of the found dot, and since we KNOW the 1st and 3rd outputs of `inputstr.partition('.')` are in fact digits, we can directly call the characteristic and mantissa `\d*` and `\d+` respectively. Runtime and storage should be about the same on sigular calls improving at scale due to less if/else and searching going on, and the logic is more straightforward.

Now, using `re.findall(<str>)` just requires an iteration wrapper...


```python
def ExtractFloatReMultiple(inputstr): #say len(inputstr) = n
    try:
        extractedstrs = re.findall(r"[-+]?(?:\d*\.*\d+)",inputstr)
        if extractedstrs == '':
            print('no float found')
            return None
    except ImportError:
        print('need regular expression package; is \'import re\' somewhere in the code?')
        return None

    print(extractedstrs)
    outs = []
    for s in extractedstrs: outs.append(ExtractFloatRe(s))
    return outs

out = ExtractFloatReMultiple("Current Level: -13.2db or 14.2 or 3")
print(out,type(out))
```

    ['-13.2', '14.2', '3']
    [-13.2, 14.2, 3] <class 'list'>
    

Beyond: consider a body of text stored as a very big string, or perhaps a list of strings if doing file I/O respecting line breaks; this function ought to make quick work of extracting *all* the numbers in that text! Helpful for data collection/cleaning, no doubt.
