Before starting you will need the following command:

**sass main.scss main.css**


# Nesting Selectors
```sass
.parent {
  color:blue;
  .child {
    font-size: 12px;
  }
}
```
Equivalent CSS:
```css
.parent{
  color: blue;
}
.parent .child{
  font-size: 12px;
}
```
# Nesting Properties
```sass
.parent{
  font: {
    family: Roboto, sans-serif;
    size: 12px;
    decoration: none;
  } 
}
```

Equivalent CSS:
```css
.parent {
  font-family: Roboto, sans-serif;
  font-size: 12 px;
  font-decoration: none;
}
```

# Assign identifier to a value
(color, px, number, string, bolean)

At the top of the scss file:
```sass
$egg-white: rgba(255, 255, 255,0.3);
```

Reference as:
```sass
background-color: $egg-white;
```

# Assign Lists and Maps to a value

Lists can be separated by spaces or commas:
```sass
$standard-border: 4px solid black;
Helvetica, Arial, sans-serif;
```
You can also create a list mad up of lists (MAP):
```sass
(key1: value1, key2: value2)
```

# Pseudo elements
& specifies where a parent selector should be inserted:

```sass
.class{
  &:hover{
    @include transform (rotatey(-180deg));
  }
}
```

Equivalent CSS:
```css
.class:hover{
  transform: rotatey(-180deg);
}
```