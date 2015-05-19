Tintin++ has its own glob-style matching system that is a bit friendlier than [regular expressions](PCRE) for [#Actions](Actions) and [#RegEx](RegEx)  This does come at the cost of more limited precision in matches.  Most patterns in Core user these rather than PCRE.  
Valid patterns:
```
Anchors:
       ^ force match of start of string.
       $ force match of end of string.

Lazy Patterns:
  %1-%99 lazy match of any text, available at &1-&99.

Class-Type Patterns:
      %w match zero to any number of letters.
      %W match zero to any number of non letters.
      %d match zero to any number of digits.
      %D match zero to any number of non digits.
      %s match zero to any number of spaces.
      %S match zero to any number of non spaces.

Wild-card Patterns:
      %? match zero or one character.
      %. match one character.
      %+ match one to any number of characters.
      %* match zero to any number of characters.

Case-sensitivity Toggling:
      %i matching becomes case insensitive.
      %I matching becomes case sensitive (default).

Control-Code preservation:
      ~ At the start of a pattern preserves all
        ANSI control/colour codes.
```

`~` Is highly important as any action that the user wants to preserve colours in must use this.