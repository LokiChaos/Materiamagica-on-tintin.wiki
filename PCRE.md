Tintin++ can use Perl Compatible Regular Expressions (PCRE) in addition to its [own](TinTin Patterns) wild-card patterns in [#Actions](Actions) and #RegEx matches.  PCRE allows for more advanced matching.  Internally tintin's glob patterns are converted to PCRE, to use PCRE directly the expression must be enclosed in {}'s. Eg:
```
#act {^You drop {.*}.$}
```
The `.*` is interpreted as a PCRE expression.  The `^` and `$` are anchors, which are both valid in PCRE and tintin matching.

# PCRE Expression Examples
Logical-Or matching is done with a `|` eg:
```
{apple|orange}
```
Will match 'apple' OR 'orange'
You can group with `()`'s eg:
```
{(A|a)pple}
```
Will match either 'Apple' or 'apple'

TODO: add more about PCRE expressions