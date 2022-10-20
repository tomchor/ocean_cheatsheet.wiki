While it is common to use two-term turbulent decompositions for a variable $`a = \overline{a} + a'`$, three-term decompositions are less intuitive but also useful: $`a = a_g + \overline a + a'`$. Considering two variables $`a`$ and $`b`$:

```math
ab =  \left( a_g + \overline a + a'\right)
      \left( b_g + \overline b + b'\right)
```

Expanding the expression we get

```math
ab = a_g b_g + a_g \overline b + a_g b' +
     \overline a b_g + \overline a \overline b + \overline a b' +
     a' b_g + a' \overline b + a'b'
```

If we wish to obtain $`\overline{ab}`$ we can simplify the above equation by noting that $`\overline a_g = a_g`$ and that $`\overline{a'} = 0`$, such that $`\overline{a' b_g} = \overline{a'} b_g = 0`$:

```math
\overline{ab} = a_g b_g + a_g \overline b +
     \overline a b_g + \overline a \overline b +
     \overline{a'b'}
```

Thus, if one wants to obtain the turbulent fluctuations around both a geostrophic and a mean state:
```math
\overline{a'b'} = \overline{ab} - a_g b_g - a_g \overline b -
     \overline a b_g - \overline a \overline b
```