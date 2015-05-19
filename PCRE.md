Tintin++ can use Perl Compatible Regular Expressions (PCRE) in addition to its [own](TinTin Patterns) wild-card patterns in [#Actions](Actions) and #RegEx matches.  PCRE allows for more advanced matching.  Internally tintin's glob patterns are converted to PCRE, to use PCRE directly the expression must be enclosed in {}'s. Eg:
```
#act {^You drop {.*}.$}
```
The `.*` is interpreted as a PCRE expression.  The `^` and `$` are anchors, which are both valid in PCRE and tintin matching.

# PCRE Expression Examples
TODO
