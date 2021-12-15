- Always use lower_case with underscores unless in **exceptions** below
  - **Exception**: use capitals with underscores when referring to some mathematical objects or abbreviations, e.g., `V`, `VFI.m`
  - **Exception**: use `CapWords` for variable function inputs, e.g.,
  ````
  G_dense = setup_grid(0, param.l_dense, param.min, param.max, ...
      'NamedDims', {1, 2}, 'Names', {'a', 'z'}, 'DxxDims', 2);
  ````
- Always add a trailing space after commas for function inputs (`f(x, y)`, not `f(x,y)`), function outputs(`[x, y] = f()`, not `[x,y] = f()`), and between logical evaluations (`if x == y`, not `if x==y`)
- We label sections using double %%'s, e.g.,
````
%% THIS IS A SECTION
% This is a comment
````
